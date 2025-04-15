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