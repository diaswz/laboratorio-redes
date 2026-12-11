# netstat

O netstat mostra as conexões e as portas do meu PC. Rodei com netstat -an.

## O que apareceu
- TCP 127.0.0.1:62504 → 0.0.0.0:0 LISTENING
- TCP 192.168.15.102:49660 → 4.150.223.97:443 ESTABLISHED

## O que eu aprendi
LISTENING é um programa esperando alguém chamar naquela porta. ESTABLISHED é uma conversa acontecendo agora. Na segunda linha, a porta 443 do servidor é o HTTPS, e a 49660 é uma porta alta que o meu PC sorteou só para essa conversa. O servidor usa porta baixa e fixa para ser achado, e eu uso porta alta sorteada porque eu sou o cliente. O 127.0.0.1 é o próprio PC falando consigo mesmo.
