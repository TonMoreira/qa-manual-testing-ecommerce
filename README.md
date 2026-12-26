# Loja Fictícia — Testes Manuais (SauceDemo / Swag Labs)

Repositório de portfólio reunindo toda a **documentação profissional de QA manual** aplicada ao e-commerce fictício [SauceDemo (Swag Labs)](https://www.saucedemo.com/), um ambiente público criado especificamente para prática e demonstração de testes de software.

---

## O que você encontra neste repositório

| Documento | Descrição |
| --- | --- |
| [`docs/plano-de-testes.md`](docs/plano-de-testes.md) | Estratégia, escopo, critérios de entrada/saída, tipos de teste, riscos e ambiente |
| [`docs/cenarios-de-teste.md`](docs/cenarios-de-teste.md) | 20 cenários detalhados (fluxos positivos, negativos e de borda) + exemplos em BDD/Gherkin |
| [`docs/matriz-de-rastreabilidade.md`](docs/matriz-de-rastreabilidade.md) | Ligação direta entre requisitos (`REQ-XX`) e casos de teste (`CT-XX`) |
| [`docs/relatorio-de-bugs.md`](docs/relatorio-de-bugs.md) | Template profissional de reporte de defeitos com severidade, prioridade e passos para reproduzir |
| [`docs/checklist-regressao.md`](docs/checklist-regressao.md) | Checklist rápido de Smoke Test e Regressão para validação pré-release |

---

## Aplicação alvo

- **Nome:** SauceDemo (Swag Labs)
- **URL:** `https://www.saucedemo.com/`
- **Usuários públicos de teste disponibilizados pela própria plataforma:**
  - `standard_user` (fluxo padrão)
  - `locked_out_user` (usuário bloqueado)
  - `problem_user` (cenários com problemas visuais/funcionais intencionais)
  - `performance_glitch_user` (cenários de lentidão)
  - Senha padrão: `secret_sauce`

---

## Fluxos cobertos
1. **Autenticação (Login / Logout)**
2. **Catálogo de produtos e ordenação**
3. **Carrinho de compras**
4. **Checkout (dados do comprador, resumo e confirmação)**
5. **Segurança básica de rotas e tratamento de erros**

---

## Autor

**Ewerton Moreira**  
- LinkedIn: [linkedin.com/in/ewerton-moreira89](https://www.linkedin.com/in/ewerton-moreira89/)  
- GitHub: [github.com/TonMoreira](https://github.com/TonMoreira)  
- Portfólio: [tonmoreira.github.io/portfolio](https://tonmoreira.github.io/portfolio/)  
- Instagram: [@ewerrtonmoreira](https://instagram.com/ewerrtonmoreira)
