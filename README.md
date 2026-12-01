# K19 SPORTS

Loja virtual demonstrativa de camisas de futebol, pronta para GitHub Pages.

## Publicar
1. Abra **Settings → Pages**.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Branch: `main`; pasta: `/(root)`; salve.
4. Aguarde a publicação e acesse o endereço informado pelo GitHub.

## Configurar WhatsApp
No final de `index.html`, procure `const WHATSAPP_NUMBER="55XXXXXXXXXXX";` e substitua pelo telefone da loja com DDI + DDD + número, somente dígitos. Exemplo fictício: `5511999999999`.

## Produtos e imagens
Os oito produtos e preços iniciais são demonstrativos. Edite o array `products` no script. Foto provisória: todos os produtos usam `assets/camisa-exemplo.jpg`. Envie a foto de referência para essa pasta com exatamente esse nome. Depois, quando tiver fotos individuais, troque o campo `image` de cada produto no array `products`, por exemplo `image:"assets/camisa-brasil.jpg"`.

## Recursos
- Layout responsivo para celular e desktop.
- Filtros por categoria e busca.
- Tamanhos P, M, G e GG.
- Carrinho com quantidades, remoção e total.
- Nome e observações opcionais.
- Pedido organizado enviado ao WhatsApp.

Não há pagamento online integrado. O pedido é enviado para confirmação pelo WhatsApp.
