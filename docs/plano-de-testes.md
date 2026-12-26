# Plano de Testes — SauceDemo (Swag Labs)

## 1. Objetivo
Validar as funcionalidades críticas do e-commerce fictício **SauceDemo (Swag Labs)** (`https://www.saucedemo.com/`), garantindo a integridade das regras de negócio, navegação, consistência dos cálculos de compra e tratamento adequado de erros antes de uma liberação em produção.

---

## 2. Escopo

### Dentro do escopo
- Autenticação (login válido, usuário bloqueado, credenciais inválidas, campos obrigatórios e logout).
- Catálogo de produtos (exibição, detalhes do item, ordenação por nome e preço).
- Carrinho de compras (adição, remoção, persistência do contador e navegação entre telas).
- Fluxo de checkout (preenchimento do formulário, validação de campos obrigatórios, cálculo de subtotal/imposto/total e conclusão do pedido).
- Validação básica de acesso a rotas internas sem autenticação.

### Fora do escopo
- Processamento real de pagamento (cartão/PIX/boleto).
- Testes de carga/estresse automatizados.
- Testes de segurança avançados (pentest).
- Integrações com transportadoras ou sistemas de nota fiscal.

---

## 3. Tipos de Teste Aplicados
- **Testes Funcionais:** validação dos fluxos esperados com base nos requisitos.
- **Testes Negativos e de Borda:** entradas inválidas, campos vazios e usuário bloqueado.
- **Testes Exploratórios:** investigação livre de inconsistências de interface e comportamento.
- **Testes de Usabilidade e UI:** clareza das mensagens, alinhamento, responsividade básica e feedbacks visuais.
- **Testes de Smoke e Regressão:** verificação rápida dos fluxos essenciais após alterações.

---

## 4. Ambiente de Teste
- **Aplicação:** `https://www.saucedemo.com/`
- **Sistema operacional:** Windows 10/11
- **Navegadores alvo:** Google Chrome (desktop) e Microsoft Edge (últimas versões)
- **Resoluções de referência:** Desktop (`1366x768` / `1920x1080`) e Mobile (`375x812` via DevTools)
- **Ferramentas de apoio:** Chrome DevTools, planilhas/Markdown para registro de casos e evidências

---

## 5. Critérios de Entrada e Saída

### Critérios de Entrada
- Ambiente público acessível e estável.
- Massa de dados (usuários de teste padrão) definida.
- Plano e cenários de teste revisados.

### Critérios de Saída
- Todos os cenários de prioridade **Alta** executados.
- Nenhum defeito **Crítico/Bloqueador** aberto sem análise ou plano de correção.
- Evidências e relatório de bugs consolidados.

---

## 6. Riscos e Mitigações
| Risco | Impacto | Mitigação |
| --- | --- | --- |
| Indisponibilidade do ambiente público | Médio | Reexecutar em outro momento e registrar evidência do horário |
| Estado residual no carrinho entre testes | Baixo | Limpar cookies/localStorage ou realizar logout/reset antes de cada bateria |
| Alterações de UI na plataforma | Baixo | Revisar seletores e descrições dos casos antes da regressão |
