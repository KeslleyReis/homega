# HÔmega · Vitrine de achados

Site estático de recomendações de organização (escritório, casa e viagem) com links de afiliado.

- `index.html`: vitrine. Os produtos ficam no bloco `<script id="dados" type="application/json">`, atualizado pela rotina diária.
- `privacidade.html`: política de privacidade.
- Publicado pelo GitHub Pages a partir da branch `main`.
- Endereços das telas: `#escritorio`, `#casa`, `#viagem`, `#favoritos`, `#p/<id>` (abre o produto pelo id do bloco de dados; link fixo para posts e pins). Links antigos `#item-N` ainda funcionam. O banner "Confiança em cada escolha" só aparece na página inicial.
- Site 100% estático com caminhos relativos: funciona igual no GitHub Pages e na Cloudflare Pages (sem etapa de build, pasta de saída = raiz).
