# Matriz de Rastreabilidade de Requisitos

Esta matriz conecta cada requisito de negócio aos respectivos casos de teste definidos em [`cenarios-de-teste.md`](cenarios-de-teste.md).

| ID Requisito | Módulo | Descrição do Requisito | Casos de Teste Relacionados |
| --- | --- | --- | --- |
| **REQ-01** | Autenticação | Permitir acesso apenas para usuários válidos e ativos | CT-001, CT-002, CT-003 |
| **REQ-02** | Autenticação | Validar obrigatoriedade dos campos de login | CT-004, CT-005 |
| **REQ-03** | Segurança / Sessão | Proteger rotas internas contra acesso sem login e permitir logout | CT-006, CT-007 |
| **REQ-04** | Catálogo | Exibir detalhes do produto e permitir ordenação por nome e preço | CT-008, CT-009, CT-010, CT-011 |
| **REQ-05** | Carrinho | Permitir adicionar, remover e manter itens selecionados | CT-012, CT-013, CT-014, CT-015 |
| **REQ-06** | Checkout | Validar dados obrigatórios do comprador e permitir cancelamento | CT-017, CT-018, CT-020 |
| **REQ-07** | Checkout | Calcular corretamente subtotal, imposto e total e concluir pedido | CT-016, CT-019 |
