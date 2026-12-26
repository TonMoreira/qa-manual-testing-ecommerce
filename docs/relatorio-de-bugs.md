# Relatório e Template de Bugs — SauceDemo

Este documento define o padrão profissional de registro de defeitos (pronto para uso em Jira, Trello, Azure DevOps ou GitHub Issues).

---

## Classificação de Severidade x Prioridade

- **Severidade (impacto técnico no sistema):**
  - `Crítica` — impede uso da aplicação ou causa perda/erro grave de dados.
  - `Alta` — funcionalidade principal comprometida sem contorno simples.
  - `Média` — comportamento incorreto com solução alternativa possível.
  - `Baixa` — ajuste visual/texto que não impede o fluxo.
- **Prioridade (urgência de negócio):** `Alta` | `Média` | `Baixa`

---

## Template de Bug Report

```markdown
### [BUG-XXX] Título curto e objetivo do defeito

- **Módulo:** (ex.: Carrinho / Checkout / Login)
- **Severidade:** Crítica | Alta | Média | Baixa
- **Prioridade:** Alta | Média | Baixa
- **Ambiente:** Navegador / Versão / SO / Resolução
- **Usuário de teste:** (ex.: standard_user / problem_user)
- **Caso de teste relacionado:** (ex.: CT-016)
- **Status:** Aberto | Em análise | Corrigido | Fechado

#### Descrição
Resumo claro do problema encontrado.

#### Pré-condições
O que precisa existir antes de iniciar os passos.

#### Passos para reproduzir
1. Acessar `https://www.saucedemo.com/`.
2. ...
3. ...

#### Resultado esperado
O que deveria acontecer segundo o requisito.

#### Resultado atual
O que realmente aconteceu.

#### Evidências
- Link ou anexo de screenshot / vídeo / log do Console ou Network (DevTools).
```

---

## Registro de Execução (Espaço para Bugs Encontrados)

> Ao executar a bateria de testes (especialmente com o usuário `problem_user`), utilize o template acima para registrar cada defeito identificado com evidência real capturada no momento do teste.
