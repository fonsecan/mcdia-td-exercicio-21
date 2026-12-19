# Mapa de atores — consulta sobre parcela do seguro-desemprego

O mapa acompanha o trabalhador que telefona ao Atendimento CAIXA Cidadão para saber quando receberá uma parcela. A jornada termina com a situação informada ou com uma consulta não resolvida. As escolhas seguem as oito rodadas de [entrevista](C_grill_transcript.md).

```mermaid
flowchart LR
    P[Pessoa de apoio<br/>opcional] -. apoia .-> T[Trabalhador]
    T -->|consulta por telefone| C[Atendimento CAIXA Cidadão]
    C --> U[Atendimento eletrônico / URA]
    U -.->|possível encaminhamento<br/>a confirmar| A[Atendente humano]
    U -.->|consulta a confirmar| S[Sistema de informações<br/>sobre parcelas]
    A -.->|consulta a confirmar| S
    U --> R{Resultado da consulta}
    A --> R
    R --> I[Situação informada]
    R --> N[Consulta não resolvida]
    X[CAIXA] -->|disponibiliza| C
    M[Ministério do Trabalho e Emprego] -.->|responsabilidade institucional<br/>pelo benefício| T
```

Linhas pontilhadas indicam participação opcional, relação institucional contextual ou interação cuja operação específica deve ser confirmada. Os caminhos entre atendimento e desfechos representam resultados possíveis da análise, não uma sequência de teclas comprovada.

| Ator ou elemento | Categoria | Papel no recorte | Evidência ou condição |
|---|---|---|---|
| Trabalhador | Pessoa usuária | Busca informação sobre a parcela. | A consulta é o ponto inicial escolhido na rodada 1. |
| Pessoa de apoio | Pessoa | Ajuda o trabalhador, quando necessário. | Participação opcional escolhida na rodada 6. |
| Atendimento CAIXA Cidadão | Canal | Recebe a consulta telefônica. | A CAIXA indica o 0800 726 0207 para acompanhar a situação da parcela. [FAQ CAIXA](https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx) |
| Atendimento eletrônico / URA | Sistema | Representa o componente automatizado do canal. | A CAIXA informa atendimento eletrônico; o menu específico permanece em aberto. [Canais CAIXA](https://www.caixa.gov.br/atendimento/Paginas/default.aspx) |
| Atendente humano | Papel profissional | Representa a possibilidade de atendimento humano. | A central oferece atendimento humano; a passagem específica da URA para essa consulta precisa ser confirmada. Rodada 4. |
| Sistema de informações sobre parcelas | Sistema hipotético | Poderia apoiar a consulta de dados. | Existência, nome e conexão com o atendimento precisam de confirmação. Rodada 8. |
| CAIXA | Instituição | Disponibiliza o canal e participa do pagamento. | [CAIXA — seguro-desemprego](https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/Paginas/default.aspx) |
| Ministério do Trabalho e Emprego | Órgão público | Responsável pelo serviço e pela definição de valor e quantidade de parcelas. | [Serviço no gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego) e FAQ CAIXA. |

Os canais alternativos do MTE foram deixados fora do desenho por escolha do estudante na rodada 7. Sua existência e a orientação da CAIXA para dúvidas de concessão e valor continuam registradas na [pesquisa final](B_relatorio_assistente_v3.md).

## Relações e responsabilidades

O trabalhador inicia a consulta junto ao Atendimento CAIXA Cidadão; uma pessoa de apoio pode ajudá-lo opcionalmente. A CAIXA disponibiliza o canal, que oferece atendimento eletrônico e humano em condições divulgadas pela instituição. A operação concreta entre a URA e o atendente permanece a confirmar. O sistema de informações sobre parcelas é uma hipótese de apoio à consulta, sem acesso ou integração comprovados. O trabalhador recebe uma resposta sobre a situação ou termina a chamada sem resposta clara. O MTE é responsável pelo serviço do seguro-desemprego e pelas definições de valor e quantidade indicadas pela CAIXA; sua inclusão mostra a responsabilidade institucional e não uma participação direta comprovada na ligação. [Canais CAIXA](https://www.caixa.gov.br/atendimento/Paginas/default.aspx) · [Serviço gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)
