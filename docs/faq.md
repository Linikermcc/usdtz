# Perguntas frequentes

**O token é emitido pela Tether?**
Não. É um BEP-20 independente que acompanha o USDT pelo próprio par de liquidez.

**Por que a verificação é Similar Match e não Exact Match?**
Porque o bytecode foi publicado pela ferramenta da Team Finance já compilado, com os parâmetros registrados em `docs/verification.md`. O código é público e legível na aba Contract da BscScan.

**Por que existe um contrato anterior?**
O primeiro tinha mint e whitelist e era sinalizado como Malicious pelo Blockaid. Este foi emitido sem mint, sem whitelist e sem taxa.

**O supply pode aumentar?**
Não. Não existe função de mint.

**O owner pode confiscar saldo?**
Não. Só atualiza metadados, transfere ou renuncia à posse.

**Por que o preço no gráfico é diferente do CoinMarketCap?**
O par on-chain é raso e forma preço próprio; o CMC usa outra referência. O par é mantido em 1:1 com USDT.

**A liquidez está travada?**
Ainda não. O lock está na lista de pendências.
