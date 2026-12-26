# Cenários e Casos de Teste — SauceDemo (Swag Labs)

**Legenda de Status:** `Pendente` | `Aprovado` | `Reprovado` | `Bloqueado`  
**Prioridade:** `Alta` | `Média` | `Baixa`

---

## Módulo 1 — Autenticação (Login e Logout)

| ID | Cenário | Tipo | Prioridade | Pré-condição | Passos | Resultado Esperado | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **CT-001** | Login com credenciais válidas | Positivo | Alta | Estar na tela de login | 1. Preencher usuário `standard_user`<br>2. Preencher senha `secret_sauce`<br>3. Clicar em `Login` | Redireciona para `/inventory.html` e exibe a lista de produtos | Pendente |
| **CT-002** | Login com usuário bloqueado | Negativo | Alta | Estar na tela de login | 1. Preencher `locked_out_user`<br>2. Preencher `secret_sauce`<br>3. Clicar em `Login` | Exibe mensagem: `Epic sadface: Sorry, this user has been locked out.` e mantém na tela de login | Pendente |
| **CT-003** | Login com senha inválida | Negativo | Alta | Estar na tela de login | 1. Preencher `standard_user`<br>2. Preencher `senha_errada`<br>3. Clicar em `Login` | Exibe erro informando que usuário e senha não correspondem | Pendente |
| **CT-004** | Login com campo usuário vazio | Negativo | Média | Estar na tela de login | 1. Deixar usuário vazio<br>2. Preencher senha<br>3. Clicar em `Login` | Exibe erro: `Epic sadface: Username is required` | Pendente |
| **CT-005** | Login com campo senha vazio | Negativo | Média | Estar na tela de login | 1. Preencher `standard_user`<br>2. Deixar senha vazia<br>3. Clicar em `Login` | Exibe erro: `Epic sadface: Password is required` | Pendente |
| **CT-006** | Acesso direto a rota interna sem login | Segurança/Borda | Alta | Usuário deslogado | 1. Acessar diretamente `/inventory.html` | Redireciona para tela de login exibindo aviso de acesso não autorizado | Pendente |
| **CT-007** | Realizar logout pelo menu lateral | Positivo | Alta | Usuário autenticado | 1. Abrir menu hambúrguer<br>2. Clicar em `Logout` | Sessão encerrada e usuário redirecionado para tela de login | Pendente |

---

## Módulo 2 — Catálogo e Ordenação de Produtos

| ID | Cenário | Tipo | Prioridade | Pré-condição | Passos | Resultado Esperado | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **CT-008** | Visualizar detalhes de um produto | Positivo | Média | Autenticado em `/inventory.html` | 1. Clicar no nome ou imagem de um produto | Abre página de detalhes com nome, imagem, descrição, preço e botão `Add to cart` | Pendente |
| **CT-009** | Ordenar produtos de A → Z e Z → A | Positivo | Média | Autenticado em `/inventory.html` | 1. Alterar seletor de ordenação para `Name (Z to A)` e depois `Name (A to Z)` | Lista reorganizada corretamente em ordem alfabética decrescente e crescente | Pendente |
| **CT-010** | Ordenar produtos por menor preço | Positivo | Alta | Autenticado em `/inventory.html` | 1. Selecionar `Price (low to high)` | Primeiro produto possui o menor preço e último o maior preço | Pendente |
| **CT-011** | Ordenar produtos por maior preço | Positivo | Média | Autenticado em `/inventory.html` | 1. Selecionar `Price (high to low)` | Primeiro produto possui o maior preço e último o menor preço | Pendente |

---

## Módulo 3 — Carrinho de Compras

| ID | Cenário | Tipo | Prioridade | Pré-condição | Passos | Resultado Esperado | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **CT-012** | Adicionar 1 produto ao carrinho | Positivo | Alta | Autenticado em `/inventory.html` | 1. Clicar em `Add to cart` em um produto | Botão muda para `Remove` e badge do carrinho exibe `1` | Pendente |
| **CT-013** | Adicionar múltiplos produtos ao carrinho | Positivo | Alta | Autenticado em `/inventory.html` | 1. Adicionar 3 produtos distintos | Badge do carrinho exibe `3` e todos constam ao abrir `/cart.html` | Pendente |
| **CT-014** | Remover produto pelo catálogo ou carrinho | Positivo | Alta | Ao menos 1 item no carrinho | 1. Clicar em `Remove` no item | Item removido, badge decrementado/ocultado e botão volta para `Add to cart` | Pendente |
| **CT-015** | Persistência do carrinho ao navegar | Positivo | Média | Ao menos 1 item no carrinho | 1. Abrir detalhes de outro produto<br>2. Voltar ao catálogo | Itens e contador do carrinho permanecem intactos | Pendente |

---

## Módulo 4 — Fluxo de Checkout

| ID | Cenário | Tipo | Prioridade | Pré-condição | Passos | Resultado Esperado | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **CT-016** | Checkout completo com dados válidos | Positivo | Alta | 1+ item no carrinho | 1. Clicar em `Checkout`<br>2. Preencher First Name, Last Name e Postal Code<br>3. Clicar em `Continue`<br>4. Validar resumo e clicar em `Finish` | Redireciona para `/checkout-complete.html` com mensagem `Thank you for your order!` | Pendente |
| **CT-017** | Validação de First Name obrigatório | Negativo | Alta | Na tela de dados do checkout | 1. Deixar `First Name` vazio<br>2. Preencher demais campos<br>3. Clicar em `Continue` | Exibe erro: `Error: First Name is required` | Pendente |
| **CT-018** | Validação de Postal Code obrigatório | Negativo | Média | Na tela de dados do checkout | 1. Preencher nome e sobrenome<br>2. Deixar `Zip/Postal Code` vazio<br>3. Clicar em `Continue` | Exibe erro: `Error: Postal Code is required` | Pendente |
| **CT-019** | Validar cálculo de Subtotal + Imposto = Total | Positivo | Alta | 2+ itens no carrinho, tela de overview | 1. Somar preços unitários dos itens<br>2. Comparar com `Item total`<br>3. Somar `Item total + Tax` e comparar com `Total` | Valores correspondem exatamente (com duas casas decimais) | Pendente |
| **CT-020** | Cancelar checkout e voltar ao carrinho | Positivo/Borda | Baixa | Na etapa de checkout | 1. Clicar em `Cancel` | Retorna à tela anterior sem perder os itens do carrinho | Pendente |

---

## Exemplos em BDD / Gherkin

```gherkin
Funcionalidade: Checkout de compra no SauceDemo
  Como um usuário autenticado
  Quero finalizar a compra dos itens no meu carrinho
  Para concluir o pedido com os valores corretos

  Cenário: Finalizar compra com sucesso
    Dado que estou autenticado com o usuário "standard_user"
    E adicionei "Sauce Labs Backpack" ao carrinho
    Quando acesso o carrinho e clico em "Checkout"
    E preencho "First Name" com "Ewerton", "Last Name" com "Moreira" e "Postal Code" com "59140000"
    E confirmo o pedido na tela de resumo
    Então devo visualizar a mensagem "Thank you for your order!"
    E o contador do carrinho deve ser limpo

  Cenário: Impedir login de usuário bloqueado
    Dado que estou na página inicial de login
    Quando informo o usuário "locked_out_user" e a senha "secret_sauce"
    E clico em "Login"
    Então devo permanecer na página de login
    E devo visualizar a mensagem "Epic sadface: Sorry, this user has been locked out."
```
