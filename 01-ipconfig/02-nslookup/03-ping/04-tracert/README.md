# tracert

O tracert mostra o caminho que o pedido faz até o destino, uma parada por linha. Rodei com tracert google.com.

## O que apareceu
- 7 paradas até o Google.
- Linha 1: Broadcom.Home, 192.168.15.1, menos de 1 ms. É o meu roteador, o gateway.
- Linhas 3 e 4: servidores do meu provedor.
- Linhas 2 e 5: asteriscos, tempo esgotado.
- Linha 7: google.com, o destino.

## O que eu aprendi
Cada linha é um roteador. A primeira é sempre o meu gateway. Se já travasse na primeira, o problema seria na minha casa. Os asteriscos só querem dizer que aquela parada não respondeu, é normal e não quer dizer que o caminho está quebrado.
