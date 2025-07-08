# Bem-vindo à Wiki do `brasil-transparente-processor`

Esse é o módulo responsável por:

- Ler todos os arquivos CSV de todas as unidades federativas
- Gerar a estrutura de objetos necessária
- Aplicar diversas regras de exclusão e normalização de despesas
- Armazenar os dados no banco de dados

O **processor** é um módulo que roda apenas localmente. Não existe atualização em tempo real dos gastos no site. A ideia é apresentar a despesa do ano do governo, e não fazer um acompanhamento contínuo.

Ou seja, o `processor` gera os dados localmente e a estrutura do banco é enviada para a nuvem. Essa decisão foi tomada porque não faz sentido hospedar na nuvem um módulo que roda apenas uma vez e consome muito processamento, o que tornaria a operação cara. É mais fácil e barato rodar em uma máquina local mais poderosa e apenas subir a estrutura SQL para ser consumida pelo `brasil-transparente-api`.

---

## Início

O `ProcessorController` recebe uma chamada `POST` com o ano que deve ser processado. Atualmente, apenas o ano **2024** possui dados disponíveis. Portanto, a chamada correta é:

```
http://localhost:8080/processYear?year=2024
```

```java
@PostMapping("/processYear")
public void processYearAndSaveOnDatabase(@RequestParam String year) {
    processorOrchestrationService.generateCompleteReportService(year);
}
```

Ao rodar o método para gerar a despesa, ProcessorOrchestrationService vai gerar os dados em dois métodos:
1. generateUniaoReport(year)
2. generateStatesReport(year)

> **Nota:**  
> Os arquivos utilizados no processamento **não estão contidos no projeto**, mas disponíveis no **Drive** indicado no `README` do módulo. Isso se deve ao fato de os arquivos serem muito pesados, o que tornaria o projeto inviável para hospedagem com esses dados.

---

# Template Method - Design Pattern

Este projeto utiliza o padrão de projeto **Template Method** para estruturar o processamento dos arquivos de despesa de forma consistente e reutilizável.

## Estrutura

A classe abstrata central é a `ExpenseGenerator`. Ela define um **fluxo comum de execução** para todos os tipos de arquivos, independentemente de serem dados federais ou estaduais.

### Essa abstração oferece métodos para:

- Leitura de arquivos (mensais ou agregados)
- Criação de `BufferedReader`
- Iteração linha por linha
- Refinamento de conteúdo da linha
- Construção da estrutura de despesa

Essas etapas são padronizadas e não variam entre os diferentes tipos de arquivos.

## Especialização

As classes concretas **estendem `ExpenseGenerator`** e implementam apenas o método `processLine`, responsável por aplicar as regras específicas para cada tipo de arquivo.

![Untitled Diagram drawio](https://github.com/user-attachments/assets/2880b31c-b5a9-4995-a0a7-4c86beff081b)

Essa arquitetura permite isolar as regras específicas de cada arquivo, mantendo todo o restante do processo centralizado e reutilizável. Em outras palavras, para cada estado novo adicionado, basta inserir um código novo referente ao arquivo que está sendo adicionado, sem tocar novamente no código já criado e sem precisar duplicar código dos outros estados. Exemplo (Bahia):

```java
@Override
    protected void processLine(List<Poder> poderList, List<String> refinedLine) {
        String poderString = refinedLine.get(5);
        String ministerio = refinedLine.get(7);
        String orgao = refinedLine.get(11);
        String unidadeGestora = refinedLine.get(12);
        String elementoDespesa = refinedLine.get(40);
        String valorString = refinedLine.get(59);
        valorString = valorString.replace(",", ".");
        double valorPagoFinal = Double.parseDouble(valorString);

        if (Objects.equals(valorPagoFinal, Constants.ZERO_DOUBLE)) {
            return;
        }

        Poder poder = poderResolverService.definePoder(poderString, poderList);
        createEntitiesAndUpdateValues(poder, ministerio, orgao, unidadeGestora, elementoDespesa, valorPagoFinal);
    }
```

Esse modelo também respeita o princípio _**Open for extension, closed for modification**_ do S**O**LID, garantindo que o código que já existe não vai ser alterado e possivelmente quebrado.

---

## Relatório Simplificado

A ideia do relatório simplificado (exibido como **Resumo dos Gastos**) é mostrar de forma **visual e proporcional** as maiores categorias de despesas da unidade federativa.

As maiores categorias são calculadas e agrupadas por métodos separados, e o restante é agrupado sob a categoria "Outros":

```java
    public void generateSimplifiedReportUniao() {
        log.info("Gerando estrutura simplificada - União");
        totalExpenses = unidadeFederativaRepository.findById(UnidadesFederativasConstants.UN_ID_STRING).get().getTotalValueSpent();
        uniaoService.calculateAndSaveUniao1(totalExpenses);
        uniaoService.calculateAndSaveUniao2(totalExpenses);
        uniaoService.calculateAndSaveUniao3(totalExpenses);
        uniaoService.calculateAndSaveUniao4(totalExpenses);
        uniaoService.calculateAndSaveUniao5(totalExpenses);
        uniaoService.calculateAndSaveUniao6(totalExpenses);
        uniaoService.calculateAndSaveUniao7(totalExpenses);
        uniaoService.calculateAndSaveUniao8(totalExpenses);
        uniaoService.calculateAndSaveUniao9(totalExpenses);
        uniaoService.calculateAndSaveUniaoOutros(totalExpenses);
    }
```

### Exemplo: Aposentadorias e Pensões

```java
    public void calculateAndSaveUniao1(double totalExpense) {
        double specificExpense = elementoDespesaRepository.findByElementoDespesaNameListOrNameOrgaoAndUnidadeFederativa
                (DespesaSimplificadaConstants.DESPESAS_APOSENTADORIAS,
                        DespesaSimplificadaConstants.FRGPS,
                        UnidadesFederativasConstants.UN_ID_LONG);
        double percentageOfTotal = calculationService.getPercentageOfTotal(specificExpense, totalExpense);
        DespesaSimplificada despesaSimplificada = new DespesaSimplificada(
                DespesaSimplificadaConstants.APOSENTADORIAS_PENSOES,
                specificExpense,
                percentageOfTotal,
                UnidadesFederativasConstants.UN_ID_LONG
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