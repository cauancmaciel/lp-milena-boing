# Correção do Popup — milenapersonal.com (Elementor Pro)

## O problema
No celular, o popup da landing page (e-book "Magra com Bunda") está
**estourando a largura da tela**: o título "Preencha o formulário abaixo e
receba..." aparece **cortado na direita** e o campo "Seu Nome" encosta na borda.

## A causa
O popup está com **largura fixa** (em pixels) e o conteúdo interno não está
limitado a 100% da largura da tela. Em telas pequenas, ele transborda.

## A correção
O arquivo [`popup-fix.css`](./popup-fix.css) limita o popup à largura da tela,
força a quebra do texto e deixa os campos do formulário 100% dentro da borda.

## Como aplicar (3 opções — escolha a mais fácil pra você)

### Opção 1 — Direto no popup (mais recomendada, afeta só este popup)
1. WordPress → **Templates → Pop-ups** (ou Elementor → Meus Templates → Pop-ups).
2. Abra o popup do e-book e clique em **Editar com Elementor**.
3. No canto inferior esquerdo, clique na **engrenagem** (Configurações do Popup).
4. Aba **Avançado** → **CSS Personalizado**.
5. Cole o conteúdo de `popup-fix.css`.
   - Dica: aqui você pode apagar o `.elementor-popup-modal ` do começo de cada
     linha, porque o CSS já fica restrito a este popup automaticamente. Mas
     funciona mesmo deixando como está.
6. **Atualizar** / Publicar.

### Opção 2 — CSS global do site
1. WordPress → **Aparência → Personalizar → CSS Adicional**.
2. Cole todo o conteúdo de `popup-fix.css`.
3. **Publicar**.

### Opção 3 — Configurações do Elementor
1. **Elementor → Configurações do Site → CSS Personalizado**.
2. Cole o conteúdo e **Atualizar**.

## Como testar
- Abra o site no celular (ou no navegador do PC apertando F12 → ícone de
  celular/modo responsivo, largura ~375px).
- Abra o popup: o título deve aparecer **inteiro**, sem corte, e o campo de
  nome deve ficar dentro da borda, centralizado.

## Observação
Os valores são conservadores (`92vw` de largura, fonte 18px no título). Se você
quiser o popup um pouco mais largo/estreito ou a fonte maior, é só ajustar
esses números — me avise que eu calibro.
