# laboratorio-redes
Laboratórios práticos de redes feitos durante meus estudos de cibersegurança.

# Diário de laboratório: redes

Anotações dos meus estudos de redes. Começo cibersegurança na FIAP em fevereiro de 2027 e estou montando a base antes. Tudo aqui eu fiz no meu PC, e deixei os erros porque também faz parte de aprender.

## 1. ipconfig

Rodei no Prompt de Comando do Windows.

- Endereço IPv4: 192.168.15.xxx
- Gateway padrão: 192.168.15.1

O IPv4 é o IP privado do meu PC, só vale dentro de casa. O gateway é o IP do meu roteador, a porta de saída da rede. Apareceu também um adaptador do Radmin VPN, com IP começando em 26. Esse não é da minha rede de casa, é uma rede virtual que o programa cria. Li ele errado na primeira vez.

## 2. nslookup

Rodei nslookup google.com.

- IPv4 do Google: 142.250.78.142
- Veio também um IPv6, comprido, com letras e dois pontos
- A resposta veio como não autoritativa

O DNS troca o nome do site pelo IP do servidor. Não autoritativa quer dizer que a resposta veio de uma cópia guardada. IPv4 e IPv6 são dois formatos de endereço, e o mesmo site pode ter os dois. Na primeira vez confundi o IP do meu gateway com o do Google.

## 3. ping

Rodei ping google.com.

- Quatro respostas de 142.250.78.142
- Tempos: 4 ms, 28 ms, 5 ms e 4 ms
- TTL: 116

O tempo é a ida e a volta do sinal. O TTL é uma contagem que cada roteador diminui no caminho, pro pacote não ficar rodando pra sempre. O ping não usa porta, é só entre IPs. Se não responde, o problema pode estar na minha rede, no roteador ou no destino.

## 4. tracert

Rodei tracert google.com. Deu 7 paradas até o Google.

- Linha 1: Broadcom.Home, 192.168.15.1, menos de 1 ms. É o meu roteador.
- Linhas 3 e 4: servidores do meu provedor
- Linhas 2 e 5: asteriscos, tempo esgotado
- Linha 7: google.com, o destino

Cada linha é um roteador, e a primeira é sempre o meu gateway. Se travasse já na primeira, o problema seria na minha casa. Os asteriscos só mostram que aquela parada não respondeu, é normal.

## 5. netstat

Rodei netstat -an.

- TCP 127.0.0.1:62504 → 0.0.0.0:0 LISTENING
- TCP 192.168.15.xxx:49660 → 4.150.223.97:443 ESTABLISHED

LISTENING é um programa esperando alguém chamar naquela porta. ESTABLISHED é uma conversa acontecendo agora. Na segunda linha, a 443 do servidor é o HTTPS, e a 49660 é uma porta alta que meu PC sorteou só pra essa conversa. O servidor usa porta baixa e fixa pra ser achado, e eu uso porta alta sorteada porque sou o cliente. O 127.0.0.1 é o próprio PC falando consigo mesmo.

## 6. Máquina virtual com Kali Linux

Montei um laboratório com VirtualBox e Kali no meu PC, que tem 16 GB de RAM. Instalei o VirtualBox e o 7-Zip, baixei a Kali 2026.3, extraí o arquivo .7z e abri pelo botão Open do VirtualBox. Ajustei a memória e deixei a rede em NAT.

A Kali nova não iniciou, deu tela de Grub Rescue. Olhei em Storage e o disco tinha só 929 MB reais, quando uma Kali pronta tem uns 15 GB. A extração tinha vindo incompleta. Tentei ligar o EFI, não resolveu. No fim usei uma Kali antiga, de 2022, que eu já tinha.

Na Kali antiga:

- IP da máquina: 10.0.2.15 (ip a)
- Ping pro google.com: 4 enviados, 4 recebidos, 0% de perda, entre 6 e 8 ms
- nslookup e host deram timeout. O ping funcionou porque usou uma resposta já guardada. Esse problema de DNS ainda não resolvi.

O VirtualBox cria uma rede privada só pra máquina virtual, no modo NAT. O IP 10.0.2.15 foi entregue pelo próprio VirtualBox, que faz o papel de roteador, e só vale lá dentro. Aprendi também a olhar o tamanho real do disco pra descobrir que o arquivo veio incompleto.

Próximo passo: baixar a Kali nova de novo, com calma, e começar o terminal Linux.

## O que estou estudando

DNS, IP, gateway, DHCP, máscara de rede, portas, TCP e UDP, modelo OSI. Próximos: Linux, SSH, firewall e pentest web.

