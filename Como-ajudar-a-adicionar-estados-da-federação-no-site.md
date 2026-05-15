[Suporte a estados foram removidas nas novas versões]

# Estrutura do Site e Coleta de Dados

## Entendendo a Estrutura dos Dados

Antes de tudo, é fundamental compreender a **estrutura do site**, pois os dados que vamos retirar dos **portais da transparência** precisam refletir essa organização hierárquica:

- Unidade Federativa > Poder > Ministério > Órgão > Unidade gestora > Unidade de Despesa

### Exemplos

- União Federal > Poder Executivo > Ministério da Defesa > Comando do Exército > Comissão do Exército Brasileiro em Washington > Material de Consumo  
- Rio Grande do Sul > Poder Judiciário > Tribunal de Justiça > Tribunal de Justiça > Tribunal de Justiça > Auxílio-Alimentação

> ⚠️ É comum haver **repetição de nomes** (como "Tribunal de Justiça > Tribunal de Justiça") ao longo da estrutura. Isso é esperado e já temos uma *issue* aberta para encurtar essa repetição futuramente.

O ponto essencial aqui é: os dados extraídos devem **seguir um fluxo que se encaixe nessa estrutura**.

---

## Estrutura dos Poderes Estaduais

Cada estado possui uma estrutura de poderes semelhante, composta por:

- **Poder Executivo**
  - Composto por secretarias (variáveis em quantidade e nome por estado)
- **Poder Judiciário**
  - Geralmente composto apenas pelo Tribunal de Justiça
  - **Exceções:** RS, SP e MG também possuem Justiça Militar do Estado
- **Poder Legislativo**
  - Sempre composto pela Assembleia Legislativa
- **Órgãos Autônomos** (sempre os três abaixo):
  - Ministério Público
  - Tribunal de Contas do Estado
  - Defensoria Pública do Estado

---

## Diferença entre Portais

O **portal da transparência de um estado** pode funcionar de duas formas:

- **Centralizado:** lista despesas de todos os poderes (ex: *Rio Grande do Sul*)
- **Fragmentado:** mostra apenas despesas do Executivo (ex: *Ceará*)  
  → Neste caso, será necessário **acessar individualmente os portais** do Judiciário, Legislativo e órgãos autônomos para obter todos os dados dos estados.

---

## Caminho Padrão para Obtenção dos Dados

A seguir, um exemplo de como obter os dados a partir do portal da transparência:

1. Pesquise por “Portal da Transparência [nome do estado]”.  
   Exemplo: `Portal da Transparência Ceará`  
   ![image](https://github.com/user-attachments/assets/7e8cf11a-ed7d-4073-ae9e-48ca4daa213f)

2. Acesse o portal e procure pela seção de **despesas**.  
   ![image](https://github.com/user-attachments/assets/dd717293-ed1e-428d-ba59-796d8ebece35)

3. Filtre pelo ano de **2024** e **baixe o arquivo em CSV**.  
   ![image](https://github.com/user-attachments/assets/be68ff95-28b0-4b97-b23e-63193acb830d)

> 💡 Cada portal terá variações:
> - Alguns reúnem dados de todos os poderes
> - Outros dividem por mês
> - Algumas opções podem estar escondidas no menu

---

## Estrutura Esperada do CSV

Após baixar o arquivo CSV, você encontrará diversas colunas. O próximo passo é:

- **Identificar as colunas que seguem a estrutura mencionada no início**


---

## Tipo de Despesa

Existem **quatro tipos** de valores relacionados à despesa pública:

- **Valor Orçado**
- **Empenhado**
- **Liquidado**
- **Pago** ✅

> 🎯 Nosso foco é **o valor “Pago”**, pois representa o que realmente saiu dos cofres públicos.

---

## Próximos Passos

Se você conseguiu identificar as colunas corretas, **parabéns e muito obrigado!** 🎉  
Você já completou **90% do trabalho**.

- Agora, basta **processar os dados com o [`brasil-transparente-processor`](https://github.com/PoxDie/brasil-transparente-processor)** para classificá-los e armazená-los.
- Já existe uma Wiki dedicada ao uso do *processor*, então não abordaremos isso aqui.

Caso não se sinta à vontade para processar os dados:
- Envie os arquivos para nós
- Informe **quais colunas se encaixam na estrutura**
- **Não remova nenhuma coluna do arquivo**, pois o arquivo completo nos ajuda mais.

---

## Suporte

Dúvidas?  
Entre em contato com a gente no [Discord](https://discord.gg/seu-link-aqui) 💬

