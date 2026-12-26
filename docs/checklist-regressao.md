# Checklist Rápido — Smoke Test & Regressão

Use este checklist para validações rápidas antes ou depois de uma entrega.

## Smoke Test (5–10 min)
- [ ] Página inicial carrega sem erros no Console do DevTools
- [ ] Login com `standard_user` funciona corretamente
- [ ] Catálogo exibe imagens, nomes e preços dos produtos
- [ ] Adicionar 1 item ao carrinho atualiza o badge
- [ ] Finalizar compra exibe `Thank you for your order!`
- [ ] Logout encerra a sessão corretamente

## Regressão Essencial
- [ ] Usuário bloqueado (`locked_out_user`) recebe mensagem de bloqueio
- [ ] Campos obrigatórios do login validados
- [ ] Acesso direto a `/inventory.html` sem sessão é bloqueado
- [ ] Ordenação (`A→Z`, `Z→A`, `menor→maior`, `maior→menor`) funciona
- [ ] Adição e remoção de múltiplos itens no carrinho
- [ ] Persistência do carrinho ao navegar entre catálogo e detalhes
- [ ] Validação de campos obrigatórios no checkout (`First Name`, `Last Name`, `Postal Code`)
- [ ] Soma de `Item total + Tax = Total` está correta
- [ ] Layout responsivo básico conferido em resolução mobile (`375x812`)
