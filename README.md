# laboratorio-redes
Laboratórios práticos de redes feitos durante meus estudos de cibersegurança.

# Laboratório de Redes

Olá! Sou o Gustavo, vou começar Cibersegurança na FIAP em fevereiro de 2027. Aqui estão os laboratórios práticos de redes que fiz durante meus estudos.

## 1. ipconfig

Mostra a configuração de rede do meu PC. Rodei no Prompt de Comando do Windows.

- Endereço IPv4: 192.168.15.102
- Gateway padrão: 192.168.15.1

O IPv4 é o IP privado do meu PC, só vale dentro da minha casa. O gateway é o IP do meu roteador, a porta de saída da rede. Também apareceu um segundo adaptador, o do Radmin VPN, com IP começando em 26. Ele não é da minha rede de casa, é uma rede virtual que o programa cria no PC. Eu li ele errado na primeira vez.

## 2. nslookup

Pergunta ao DNS qual é o IP de um nome. Rodei com nslookup google.com.

- IPv4 do Google: 142.250.78.142
- Também veio um endereço IPv6, mais comprido, com letras e dois pontos.
- A resposta veio como não autoritativa.

O DNS troca o nome do site pelo IP do servidor. Não autoritativa só quer dizer que a resposta veio de uma cópia guardada. IPv4 e IPv6 são dois formatos de endereço, e o mesmo site pode ter os dois. Na primeira vez eu li o IP do meu gateway achando que era do Google.

## 3. ping

Manda um sinal para um endereço e espera a resposta. Rodei com ping google.com.

- Quatro respostas de 142.250.78.142
- Tempos: 4 ms, 28 ms, 5 ms e 4 ms
- TTL: 116 em todas

O tempo é a ida e a volta do sinal, do meu PC até o Google e de volta. O TTL é uma contagem que cada roteador diminui no caminho, para o pacote não ficar rodando para sempre. O ping não usa porta, é só entre IPs. Se ele não responde, o problema pode estar na minha rede, no roteador ou no destino.

## 4. tracert

Mostra o caminho que o pedido faz até o destino, uma parada por linha. Rodei com tracert google.com.

- 7 paradas até o Google.
- Linha 1: Broadcom.Home, 192.168.15.1, menos de 1 ms. É o meu roteador, o gateway.
- Linhas 3 e 4: servidores do meu provedor.
- Linhas 2 e 5: asteriscos, tempo esgotado.
- Linha 7: google.com, o destino.

Cada linha é um roteador. A primeira é sempre o meu gateway. Se já travasse na primeira, o problema seria na minha casa. Os asteriscos só querem dizer que aquela parada não respondeu, é normal.

## 5. netstat

Mostra as conexões e as portas do meu PC. Rodei com netstat -an.

- TCP 127.0.0.1:62504 → 0.0.0.0:0 LISTENING
- TCP 192.168.15.102:49660 → 4.150.223.97:443 ESTABLISHED

LISTENING é um programa esperando alguém chamar naquela porta. ESTABLISHED é uma conversa acontecendo agora. Na segunda linha, a porta 443 do servidor é o HTTPS, e a 49660 é uma porta alta que o meu PC sorteou só para essa conversa. O servidor usa porta baixa e fixa para ser achado, e eu uso porta alta sorteada porque sou o cliente. O 127.0.0.1 é o próprio PC falando consigo mesmo.

## 6. Máquina virtual com Kali Linux

Montei um laboratório com VirtualBox e Kali Linux no meu PC, que tem 16 GB de RAM.

O que fiz:

- Instalei o VirtualBox e o 7-Zip.
- Baixei a imagem da Kali 2026.3 para VirtualBox e extraí o arquivo .7z.
- Abri a máquina pelo botão Open do VirtualBox, ajustei a memória em Settings e deixei a rede em NAT.

O problema que deu: a Kali nova não iniciou, apareceu a tela de Grub Rescue, de falha de boot. Olhei em Storage e vi que o disco tinha só 929 MB de tamanho real, quando uma Kali pronta tem uns 15 GB. Ou seja, a extração tinha vindo incompleta. Tentei ligar o EFI, mas não resolveu. No fim usei uma Kali antiga, de 2022, que eu já tinha na lista.

O que apareceu na Kali antiga:

- IP da máquina: 10.0.2.15 (comando ip a)
- Ping para google.com: 4 pacotes enviados, 4 recebidos, 0% de perda, tempos entre 6 e 8 ms
- nslookup e host falharam com timeout. O ping funcionou porque usou uma resposta já guardada. Esse problema de DNS eu ainda não resolvi.

O VirtualBox cria uma rede privada só para a máquina virtual, no modo NAT. O IP 10.0.2.15 foi entregue pelo próprio VirtualBox, que faz o papel de roteador, e só vale dentro dela. Aprendi também a olhar o tamanho real do disco para descobrir que o arquivo veio incompleto.

Próximo passo: refazer o download da Kali nova com calma e começar os comandos de terminal Linux.

## O que estou aprendendo

DNS, IP, gateway, DHCP, máscara de rede, portas, TCP e UDP, modelo OSI. Próximos temas: Linux, SSH, firewall e pentest web.
