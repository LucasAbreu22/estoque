# Requisitos funcionais — CGraf Estoque

**Projeto:** CGraf Estoque  
**Categoria:** Requisitos funcionais  
**Identificadores:** RF01 a RF09

Este documento especifica as funcionalidades e os comportamentos esperados do sistema CGraf Estoque. Os requisitos devem ser utilizados como referência durante o planejamento, desenvolvimento, validação e manutenção da aplicação.

## RF01 — Manter materiais

**Relevância:** Alta  
**Relacionamento:** RNF02

### Descrição

O sistema deverá permitir o cadastro, a listagem, a edição e a exclusão de materiais.

Cada material deverá possuir as seguintes informações:

| Campo                  | Descrição                                                          |
| ---------------------- | ------------------------------------------------------------------ |
| Código                 | Identificador do material                                          |
| Descrição              | Nome ou descrição do material                                      |
| Unidade base de medida | Unidade, folha, metro, entre outras                                |
| Unidade de compra      | Resma, caixa, rolo, entre outras                                   |
| Categoria              | Papéis, insumos, acabamento ou outros                              |
| Fator de conversão     | Relação entre a unidade de compra e a unidade base                 |
| Quantidade mínima      | Quantidade mínima de estoque                                       |
| Custo unitário         | Custo associado ao material                                        |
| Localização            | Local onde o material está armazenado                              |
| Data de criação        | Data de inclusão do registro                                       |
| Data de edição         | Data da última alteração                                           |
| Visibilidade           | Indicador de disponibilidade do registro (1 = visível; 0 = oculto) |

### Regras de funcionamento

- As listagens deverão considerar o campo de visibilidade. Somente materiais com valor `1` deverão ser exibidos.
- A exclusão de materiais deverá ser lógica, alterando o campo de visibilidade para `0`, sem remover fisicamente o registro.
- Os materiais deverão utilizar informações dos lotes associados para calcular o saldo em estoque e permitir o rastreamento das movimentações.

### Entrada de materiais

A entrada deverá permitir selecionar um material previamente cadastrado, informar o lote e lançar a quantidade recebida.

A quantidade poderá ser informada:

- Na unidade de compra, utilizando o fator de conversão cadastrado para calcular a quantidade correspondente na unidade base.
- Diretamente na unidade base, quando essa opção for selecionada.

### Saída de materiais

A saída deverá permitir selecionar um material cadastrado, escolher um de seus lotes e informar a quantidade retirada, utilizando obrigatoriamente a unidade base de medida.

### Impacto no estoque

As entradas e saídas deverão refletir diretamente na quantidade disponível do lote correspondente.

---

## RF02 — Manter lotes

**Relevância:** Alta  
**Relacionamento:** RNF03

### Descrição

O sistema deverá permitir o cadastro, a edição e a exclusão de lotes associados aos materiais cadastrados.

O cadastro de um material será obrigatório antes da criação de movimentações relacionadas a ele.

Cada lote deverá possuir as seguintes informações:

| Campo              | Descrição                                         |
| ------------------ | ------------------------------------------------- |
| ID do material     | Identificador do material ao qual o lote pertence |
| Número do lote     | Identificação do lote                             |
| Data de vencimento | Data de vencimento, quando aplicável              |
| Quantidade         | Quantidade disponível no lote                     |

### Regras de funcionamento

- Um lote deverá estar obrigatoriamente associado a um material existente.
- Deverá ser possível editar as informações do lote.
- Deverá ser possível excluir um lote quando necessário.

---

## RF03 — Gerar relatório de materiais

**Relevância:** Alta  
**Relacionamento:** RNF03

### Descrição

O sistema deverá permitir a geração de um relatório em formato PDF contendo informações de todos os materiais catalogados.

O relatório deverá apresentar:

| Informação      | Descrição                               |
| --------------- | --------------------------------------- |
| Data de emissão | Data em que o relatório foi gerado      |
| Descrição       | Descrição do material                   |
| Unidade base    | Unidade base de medida do material      |
| Quantidade      | Quantidade total disponível do material |

O relatório deverá contemplar todos os materiais catalogados, conforme os critérios de inclusão definidos para a consulta.

---

## RF04 — Manter usuários

**Relevância:** Alta  
**Relacionamento:** RNF03

### Descrição

O sistema deverá permitir a listagem, a edição e a exclusão de usuários cadastrados.

Cada usuário deverá possuir as seguintes informações:

| Campo           | Descrição                                                          |
| --------------- | ------------------------------------------------------------------ |
| Nome            | Nome do usuário                                                    |
| Ponto           | Identificação funcional do usuário                                 |
| Senha           | Credencial de acesso ao sistema                                    |
| Data de criação | Data de inclusão do registro                                       |
| Data de edição  | Data da última alteração                                           |
| Visibilidade    | Indicador de disponibilidade do registro (1 = visível; 0 = oculto) |

### Regras de funcionamento

- As listagens deverão considerar o campo de visibilidade. Somente usuários com valor `1` deverão ser exibidos.
- A exclusão de usuários deverá ser lógica, alterando o campo de visibilidade para `0`, sem remover fisicamente o registro.

---

## RF05 — Gerar movimentações

**Relevância:** Alta  
**Relacionamento:** RNF03

### Descrição

O sistema deverá registrar as movimentações de entrada e saída de materiais, mantendo o histórico das operações realizadas.

Cada movimentação deverá armazenar as seguintes informações:

| Informação             | Descrição                                                  |
| ---------------------- | ---------------------------------------------------------- |
| Materiais movimentados | Materiais envolvidos na operação                           |
| Lotes                  | Lotes associados aos materiais movimentados                |
| Quantidade             | Quantidade movimentada                                     |
| Código SIGMAS          | Código de identificação da operação, aplicável às entradas |
| Ponto do responsável   | Identificação funcional do responsável pelo almoxarifado   |
| Nome do responsável    | Nome do responsável pelo almoxarifado                      |
| Ponto do solicitante   | Identificação funcional do solicitante                     |
| Nome do solicitante    | Nome do solicitante                                        |
| Data da movimentação   | Data em que a operação foi realizada                       |

### Regras de funcionamento

- Cada operação de entrada ou saída deverá gerar um registro de movimentação.
- As movimentações deverão impactar diretamente os saldos dos materiais e dos respectivos lotes.
- Deverá ser possível visualizar os itens associados a uma movimentação.
- Deverá ser possível excluir itens de uma movimentação.
- Quando um item de movimentação for excluído, a quantidade correspondente deverá retornar ao estoque do lote associado.

---

## RF06 — Gerar relatório de movimentações

**Relevância:** Média  
**Relacionamento:** RNF03

### Descrição

O sistema deverá permitir a geração de um relatório consolidado das movimentações de estoque, apresentando informações sobre todos os materiais cadastrados.

O relatório deverá apresentar:

| Informação            | Descrição                                     |
| --------------------- | --------------------------------------------- |
| Material              | Identificação do material                     |
| Unidade               | Unidade base de medida                        |
| Saldo total           | Quantidade total em estoque                   |
| Entradas              | Quantidade total de entradas                  |
| Saídas                | Quantidade total de saídas                    |
| Saldo do ano anterior | Quantidade remanescente do exercício anterior |

---

## RF07 — Auditar logs

**Relevância:** Média  
**Relacionamento:** RNF03

### Descrição

O sistema deverá permitir a consulta dos registros de LOG gerados pela aplicação.

### Regras de funcionamento

- Deverá ser possível visualizar os registros de LOG do sistema.
- Deverá ser possível aplicar filtros para refinar as consultas de acordo com a necessidade do usuário.

A estrutura e os dados registrados nos LOGs deverão seguir as especificações estabelecidas no requisito RNF03.

---

## RF08 — Manter pedidos

**Relevância:** Média  
**Relacionamento:** RNF03

### Descrição

O sistema deverá permitir a criação e a edição de pedidos de materiais, armazenando as informações relacionadas à solicitação.

Cada pedido deverá possuir as seguintes informações:

| Campo                 | Descrição                                                          |
| --------------------- | ------------------------------------------------------------------ |
| ID                    | Identificador do pedido                                            |
| Nome do solicitante   | Nome de quem realizou a solicitação                                |
| Data da solicitação   | Data de criação do pedido                                          |
| Data de conclusão     | Data em que o pedido foi concluído                                 |
| Status                | Concluído, pendente ou cancelado                                   |
| Visibilidade          | Indicador de disponibilidade do registro (1 = visível; 0 = oculto) |
| Materiais solicitados | Materiais associados ao pedido                                     |

### Regras de funcionamento

- Deverá ser possível editar as informações do pedido enquanto seu status não for `concluído` ou `cancelado`.
- As alterações permitidas deverão contemplar os dados do solicitante e os materiais solicitados.
- Pedidos concluídos ou cancelados não poderão ser editados.

### Conclusão do pedido

Para concluir um pedido:

1. O pedido deverá possuir pelo menos um material associado.
2. A seleção dos lotes deverá apresentar somente os lotes dos materiais incluídos no pedido.
3. Um mesmo material poderá ter quantidades retiradas de mais de um lote.
4. Não deverá existir limitação de quantidade de lotes selecionados para atender à solicitação.

A conclusão deverá resultar na retirada dos materiais do estoque, conforme os lotes e as quantidades selecionadas.

---

## RF09 — Manter materiais do pedido

**Relevância:** Média  
**Relacionamento:** RNF03

### Descrição

O sistema deverá permitir a associação de materiais aos pedidos previamente cadastrados.

Cada item de pedido deverá possuir as seguintes informações:

| Campo               | Descrição                            |
| ------------------- | ------------------------------------ |
| ID do pedido        | Identificador do pedido associado    |
| ID do material      | Identificador do material solicitado |
| Quantidade desejada | Quantidade solicitada do material    |

### Regras de funcionamento

- A associação dos materiais deverá ocorrer após a criação do pedido.
- Deverá ser possível editar a quantidade desejada de cada material.
- Deverá ser possível incluir novos materiais no pedido.
- Deverá ser possível remover materiais do pedido.
- As operações de inclusão, edição e remoção somente poderão ocorrer enquanto o pedido não estiver com status `concluído` ou `cancelado`.
