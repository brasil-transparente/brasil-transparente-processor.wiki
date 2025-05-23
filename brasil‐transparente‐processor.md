# Bem-vindo à Wiki do `brasil-transparente-processor`

Esse é o módulo responsável por:

- Ler todos os arquivos CSV de todos os poderes da União  
- Gerar a estrutura necessária  
- Aplicar diversas regras de exclusão e normalização de despesa  
- Armazenar os dados no banco de dados  

O **processor** é um módulo que roda apenas localmente. Não existe atualização em tempo real dos gastos no site — a ideia é apresentar a despesa do ano do governo, e não fazer um acompanhamento contínuo.

Ou seja, o `processor` gera os dados localmente e a estrutura do banco é enviada para a nuvem. Essa decisão foi tomada porque não faz sentido hospedar na nuvem um módulo que roda apenas uma vez e consome muito processamento, o que tornaria a operação cara. É mais fácil e barato rodar em uma máquina local mais poderosa e apenas subir a estrutura SQL para ser consumida pelo `brasil-transparente-api`.

---

## Início

O `MainGeneratorController` recebe uma chamada `POST` com o ano que deve ser processado. Atualmente, apenas o ano **2024** possui dados disponíveis. Portanto, a chamada correta é:

```
http://localhost:8080/processYear?year=2024
```

```java
@PostMapping("/processYear")
public String processYearAndSaveOnDatabase(@RequestParam String year) {
    mainGeneratorService.generateCompleteReportService(year);
    return "[SAVED ON DATABASE]";
}
```

Ao rodar o método para gerar a despesa, os poderes abaixo são processados na seguinte ordem:

1. Executivo  
2. Judiciário  
3. Legislativo  
4. Órgãos Autônomos

> **Nota:**  
> Os arquivos utilizados no processamento **não estão contidos no projeto**, mas disponíveis no **Drive** indicado no `README` do módulo. Isso se deve ao fato de os arquivos serem muito pesados, o que tornaria o projeto inviável para hospedagem com esses dados.

---

## Executivo

### Leitura de dados

O código busca os arquivos no caminho configurado. Eles estão divididos em 12 partes, uma por mês, seguindo a estrutura do próprio Portal da Transparência. Esses arquivos possuem muitas colunas, mas a maioria é desnecessária.

O processador garante que o arquivo possua as **47 colunas obrigatórias**, mas lê apenas as seguintes:

```java
String nameMinisterio = refinedList.get(2);
String nameOrgao = refinedList.get(4);
String nameUnidadeGestora = refinedList.get(6);
String nameUnidadeOrcamentaria = refinedList.get(10);
String nameGrupoDeDespesa = refinedList.get(36);
String nameElementoDespesa = refinedList.get(38);
```

---

### Remoção de despesas

Após o tratamento dos dados, algumas despesas são **removidas/ignoradas** do cálculo:

1. Despesas com valor pago igual a zero  
2. Amortização da dívida (que é rolada pelo Governo e não constitui despesa efetiva)  
3. Repasses a Estados e Municípios (valores que pertencem às esferas locais e devem ser auditados por seus respectivos portais)

```java
if (Objects.equals(valorPago, Constants.ZERO_DOUBLE)
    || Objects.equals(nameElementoDespesa, Constants.REPASSES)
    || Objects.equals(nameGrupoDeDespesa, Constants.AMORTIZACAO_DIVIDA)) {
    continue;
}
```

> Com isso, restam apenas os valores **efetivamente pagos pelo Governo Federal**.

---

### Sem Informação

Algumas vezes o Governo divulga despesas com valores "Sem Informação". O código realiza um ajuste para refletir essa condição nos dados finais.

```java
if (Objects.equals(nameMinisterio,Constants.SEM_INFORMACAO)) {
    nameMinisterio = replaceMinisteroName(nameUnidadeOrcamentaria);
    nameOrgao = Constants.SEM_INFORMACAO;
    nameUnidadeGestora = Constants.SEM_INFORMACAO;
}
```

---

### Embaixadas e Consulados

Algumas embaixadas e consulados informam suas despesas em moedas locais ou em dólares, ao invés de reais. Como não há informação sobre qual cotação foi utilizada, o código assume a cotação do **dia 15 de junho** como referência para converter os valores para Real.

```java
if (Objects.equals(nameMinisterio, EmbaixadasConstants.MINISTERIO_RELACOES_EXTERIORES_ORIGINAL)) {
    valorPago = convertCurrency(nameUnidadeGestora, valorPago);
    nameUnidadeGestora = mergeEmbassyNames(nameUnidadeGestora);
}
```

> Essa não é uma solução perfeita, pois haverá uma diferença em relação ao valor real, mas é a única alternativa viável.  
>  
> Os valores de conversão estão definidos na classe `Currency2024Constants`.

---

### Criação da estrutura

A estrutura de dados segue, em parte, o modelo do Portal da Transparência:

```
Poder > Ministério > Órgão > Unidade Gestora > Elemento de Despesa
```

```java
Ministerio ministerioReceived = generalGeneratorService.findOrCreateMinisterio(nameMinisterio, poder);
Orgao orgaoReceived = generalGeneratorService.findOrCreateOrgao(nameOrgao, ministerioReceived);
UnidadeGestora unidadeGestoraReceived = generalGeneratorService.findOrCreateUnidadeGestora(nameUnidadeGestora, orgaoReceived);
ElementoDespesa elementoDespesaReceived = generalGeneratorService.findOrCreateNewElementoDespesa(nameElementoDespesa, unidadeGestoraReceived);
```

- Os primeiros quatro níveis formam uma **cadeia hierárquica**
- O **Elemento de Despesa** descreve o tipo da despesa vinculada à Unidade Gestora

Despesas com o mesmo nome (como "Auxílio Alimentação") podem ser emitidas várias vezes para a mesma Unidade Gestora. O código lida com isso da seguinte forma:

```java
public ElementoDespesa findOrCreateNewElementoDespesa(String nameElementoDespesaLine, UnidadeGestora unidadeGestora) {
        if (!unidadeGestora.getListElementoDespesa().isEmpty()) {
            for (ElementoDespesa elementoDespesa : unidadeGestora.getListElementoDespesa()) {
                if (Objects.equals(nameElementoDespesaLine, elementoDespesa.getNameElementoDespesa())) {
                    return elementoDespesa;
                }
            }
        }
        return createElementoDespesa(nameElementoDespesaLine, unidadeGestora);
    }
```

- Cria uma nova estrutura caso ainda não tenha processado aquela Unidade Gestora  
- Ou **soma** à estrutura já existente, evitando duplicidade de dados

---

### Precatórios e RPVs

Após montar toda a estrutura de gastos do Executivo, o valor total é salvo. No entanto, ainda **não estão incluídas** as despesas com **Precatórios e RPVs** — sentenças judiciais que o Governo precisa pagar e que **não estão no Portal da Transparência**, mas sim nos portais do Judiciário.

Dois tribunais disponibilizam esses dados:

- STF  
- Justiça Federal

Métodos adicionais percorrem esses tribunais para capturar e integrar essas despesas à estrutura do Executivo.

```java
private void peekOnJudiciaryAndComplementStructure(String year) {
    peekOnStfAndComplementStructure();
    peekOnFederalJusticeAndComplementStructure(year);
}
```

---

### Finalização do Executivo

Com todas as despesas (inclusive Precatórios e RPVs) calculadas, o processo:

1. Soma os valores novamente  
2. Cria os relacionamentos entre os objetos

```java
generalGeneratorService.aggregateAllPowerSpending(poder);
generalGeneratorService.setRelationships(poder);
log.info("Poder Executivo - Finalizado");
return poder;
```

## Judiciário

Agora, todos os tribunais que compõem o Poder Judiciário Federal serão processados:

```java
public Poder generateJudiciaryBranch(String year) {
    log.info("Poder Judiciário - Iniciando");
    generateSuperiorTribunalFederal();
    generateStandardJustice(year, SUPERIOR_TRIBUNAL_JUSTICA);
    generateStandardJustice(year, JUSTICA_MILITAR);
    generateStandardJustice(year, JUSTICA_FEDERAL);
    generateStandardJustice(year, JUSTICA_ELEITORAL);
    generateStandardJustice(year, JUSTICA_TRABALHO);
    generateStandardJustice(year, JUSTICA_DF_TERRITORIOS);
    generateStandardJustice(year, CONSELHO_NACIONAL_JUSTICA);
    generalGeneratorService.aggregateAllPowerSpending(poder);
    generalGeneratorService.setRelationships(poder);
    log.info("Poder Judiciário - Finalizado");
    return poder;
}
```

O código irá buscar o arquivo contendo os dados do STF e processá-lo de forma praticamente idêntica ao módulo do Executivo. A principal diferença está na quantidade de colunas e nas colunas específicas que são salvas.

### Regras de Exclusão

Neste módulo, são excluídos:
- Valores com pagamento zerado.
- Valores referentes a sentenças judiciais, que já foram contabilizados no módulo do Executivo.

```java
if (Objects.equals(planoOrcamentario, SENTENCAS_JUDICIAIS) 
        || Objects.equals(valor, Constants.ZERO_DOUBLE)) {
    continue;
}
```

### Estrutura de Dados

A estrutura criada segue o mesmo padrão do Executivo, utilizando a hierarquia:

**Poder → Ministério → Órgão → Unidade Gestora → Elemento de Despesa**

```java
Ministerio ministerioReceived = generalGeneratorService.findOrCreateMinisterio(SUPREMO_TRIBUNAL_FEDERAL, poder);
Orgao orgaoReceived = generalGeneratorService.findOrCreateOrgao(SUPREMO_TRIBUNAL_FEDERAL, ministerioReceived);
UnidadeGestora unidadeGestoraReceived = generalGeneratorService.findOrCreateUnidadeGestora(SUPREMO_TRIBUNAL_FEDERAL, orgaoReceived);
ElementoDespesa elementoDespesaReceived = generalGeneratorService.findOrCreateNewElementoDespesa(planoOrcamentario, unidadeGestoraReceived);

generalGeneratorService.updateTotalValueSpent(ministerioReceived, orgaoReceived, unidadeGestoraReceived, elementoDespesaReceived, valor);
```

### Processamento dos Demais Tribunais

Os demais tribunais federais possuem arquivos com estrutura idêntica. Por isso, são processados por um método genérico, que recebe o ano e o nome do tribunal como parâmetro:

```java
generateStandardJustice(year, SUPERIOR_TRIBUNAL_JUSTICA);
generateStandardJustice(year, JUSTICA_MILITAR);
generateStandardJustice(year, JUSTICA_FEDERAL);
generateStandardJustice(year, JUSTICA_ELEITORAL);
generateStandardJustice(year, JUSTICA_TRABALHO);
generateStandardJustice(year, JUSTICA_DF_TERRITORIOS);
generateStandardJustice(year, CONSELHO_NACIONAL_JUSTICA);
```

A lógica segue o mesmo padrão do STF: leitura das colunas, eliminação de valores zerados e de precatórios e RPVs. A única diferença relevante é que os arquivos desses tribunais estão organizados por mês. Portanto, o código percorre 12 arquivos `.csv` para cada tribunal:

```java
private void generateStandardJustice(String year, String tribunal) {
    int month = 1;
    while (month <= 12) {
        String yearString = String.valueOf(year);
        String monthString = String.format("%02d", month);
        String documentNumber = yearString + monthString;
        String relativePath = "/Judiciario/" + tribunal + "/" + documentNumber + ".csv";
        String filePath = Paths.get(csvPath, relativePath).toString();
        String delimiter = "\t";
        createStandardJusticeExpenseStrucutre(filePath, delimiter, month, tribunal);
        month++;
    }
}
```

### Finalização

Ao final do processamento, todos os valores de despesa dos tribunais são somados sob o Poder Judiciário, e os relacionamentos necessários são criados para o banco de dados:

```java
generalGeneratorService.aggregateAllPowerSpending(poder);
generalGeneratorService.setRelationships(poder);
log.info("Poder Judiciário - Finalizado");
return poder;
```

## Legislativo

Sem grandes diferenças: a lógica é a mesma utilizada no Executivo e Judiciário. Aqui, o processo é dividido entre a **Câmara dos Deputados** e o **Senado**:

```java
public Poder generateLegislativeBranch() {
    log.info("Poder Legislativo - Iniciando");
    generateCamaraDeputados();
    generateSenado();
    generalGeneratorService.aggregateAllPowerSpending(poder);
    generalGeneratorService.setRelationships(poder);
    log.info("Poder Legislativo - Finalizado");
    return poder;
}
```

A única exclusão feita é para valores zerados:

```java
if (Objects.equals(valor, Constants.ZERO_DOUBLE)) {
    continue;
}
```

---

## Órgãos Autônomos

Segue a mesma lógica das outras estruturas:

```java
public Poder generateOrgaosAutonomos(String year) {
    log.info("Orgãos Autônomos - Iniciando");
    generateTribunalContasUniao(year);
    generateDefensoriaPublicaUniao();
    generateMinisterioPublico(MINISTERIO_PUBLICO_FEDERAL);
    generateMinisterioPublico(MINISTERIO_PUBLICO_TRABALHO);
    generateMinisterioPublico(MINISTERIO_PUBLICO_MILITAR);
    generateMinisterioPublico(MINISTERIO_PUBLICO_DF_TERRITORIOS);
    generateMinisterioPublico(ESCOLA_SUPERIOR_MINISTERIO_PUBLICO_UNIAO);
    generalGeneratorService.aggregateAllPowerSpending(poder);
    generalGeneratorService.setRelationships(poder);
    log.info("Órgãos Autônomos - Finalizado");
    return poder;
}
```

---

## Ajustes Finais

### 1. Soma dos valores totais:

```java
double gastoTotalValue = generalGeneratorService.aggregateAndSaveTotalExpense(poderList);
```

### 2. Remoção de despesas negativas ou zeradas:

Essas despesas geralmente representam estornos e **não devem aparecer no relatório**:

```java
generalGeneratorService.removeNegativeOrZeroExpenses(poderList);
```

### 3. Cálculo de porcentagens para cada nível hierárquico:

```java
generalGeneratorService.setTotalPercentages(poderList, gastoTotalValue);
```

### 4. Correção de nomes:

Os nomes originais dos arquivos do governo possuem várias inconsistências. A padronização ocorre aqui:

```java
nameCorrector.refactorNames(poderList);
```

A classe `NameCorrector.java` contém um grande `switch` com as correções específicas para cada nome problemático.

### 5. Salvando no banco:

```java
generalGeneratorService.saveStructure(poderList);
```

---

## Relatório Simplificado

A ideia do relatório simplificado (exibido como **Resumo dos Gastos**) é mostrar de forma **visual e proporcional** as maiores categorias de despesas da União.

As **nove maiores** categorias são calculadas e agrupadas por métodos separados, e o restante é agrupado sob a categoria "Outros":

```java
public void generateSimplifiedReport() {
    log.info("Gerando estrutura simplificada");
    allMoneySpent = gastoTotalRepository.findAll().getFirst().getGastoTotalValue();
    calculateAndSave1();
    calculateAndSave2();
    calculateAndSave3();
    calculateAndSave4();
    calculateAndSave5();
    calculateAndSave6();
    calculateAndSave7();
    calculateAndSave8();
    calculateAndSave9();
    calculateAndSaveOutros();
}
```

### Exemplo: Aposentadorias e Pensões

```java
private void calculateAndSave1() {
    double totalValueSpent = elementoDespesaRepository.findByElementoDespesaNameListOrNameOrgao(
        SimplifiedConstants.DESPESAS_APOSENTADORIAS,
        SimplifiedConstants.FRGPS
    );

    double percentageOfTotal = getPercentageOfTotal(totalValueSpent);

    DespesaSimplicada despesaSimplificada = new DespesaSimplicada(
        SimplifiedConstants.APOSENTADORIAS_PENSOES,
        totalValueSpent,
        percentageOfTotal
    );

    despesaSimplificadaRepository.save(despesaSimplificada);
}
```

O código busca todos os valores relacionados a aposentadorias e pensões no banco. Como o governo contabiliza esses valores em diversos ministérios, esse agrupamento ajuda a trazer clareza à real estrutura dos gastos.

A lista de nomes mapeados pode ser encontrada na constante:

```java
public static final List<String> DESPESAS_APOSENTADORIAS = List.of(
    "Aposentadorias do RGPS - Área Urbana",
    "Aposentadorias do RGPS - Área Rural",
    "Aposentadorias, Reserva Remunerada e Reformas",
    "Aposentadorias e Pensões Civis da União",
    "Aposentadorias RPPS, reserva remunerada e reforma militar",
    "Aposentadorias",
    "Aposentadoria originária de subsídios - Pessoal civil",
    "Férias Vencidas e Proporcionais a Aposentados Civis",
    "Pensões do RGPS - Área Urbana",
    "Pensões do RGPS - Área Rural",
    "Pensões Especiais",
    "Pensões",
    "Pensões Civis",
    "13 Salário - Pensões Civis",
    "Complementação de Pensões - Pessoal Civil",
    "Vantagens Incorporadas - Pensionistas",
    "Pensões do RPPS e do Militar",
    "Pensões Oriundas de Adicional de Qualificação - Civis",
    "Pensões Especiais - Pessoal Civil",
    "Benefício Especial Lei 12.618/2012 - Pensão",
    "Pensões e indenizações oriundas de débitos periódicos vinculados a sentença judicial",
    "Benefício Mensal ao Deficiente e ao Idoso",
    "Contribuição a Entidades Fechadas de Previdência",
    "Contribuição da União, autarquias e fundações para o custeio da previdência dos servidores federais",
    "Contribuições a entidades fechadas de previdência",
    "Contribuição Previdenciária - Serviços Terceiros (PF)",
    "Contribuição a Entidade Fechada de Previdência",
    "Contribuições Previdenciárias - INSS",
    "Contribuições previdenciárias - Serviços de terceiros"
);
```

Essa mesma lógica se repete para todas as outras grandes categorias de despesas. Cada uma será salva no banco de forma individual.

---

Com isso, o **`brasil-transparente-processor`** finaliza seu trabalho. A estrutura de dados está pronta para ser utilizada pela **`brasil-transparente-api`**.