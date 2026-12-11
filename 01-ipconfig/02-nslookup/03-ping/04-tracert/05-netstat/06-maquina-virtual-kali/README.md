# Máquina virtual com Kali Linux

Montei um laboratório com VirtualBox e Kali Linux no meu PC, que tem 16 GB de RAM.

## O que eu fiz
- Instalei o VirtualBox e o 7-Zip.
- Baixei a imagem da Kali 2026.3 para VirtualBox e extraí o arquivo .7z.
- Abri a máquina pelo botão Open do VirtualBox, ajustei a memória em Settings e deixei a rede em NAT.

## O problema que deu
A Kali nova não iniciou: apareceu a tela de Grub Rescue, de falha de boot. Olhei em Storage e vi que o disco tinha só 929 MB de tamanho real, quando uma Kali pronta tem uns 15 GB. Ou seja, a extração tinha vindo incompleta. Tentei ligar o EFI, mas não resolveu. No fim usei uma Kali antiga, de 2022, que eu já tinha na lista.

## O que apareceu na Kali antiga
- IP da máquina: 10.0.2.15 (comando ip a)
- Ping para google.com: 4 pacotes enviados, 4 recebidos, 0% de perda, tempos entre 6 e 8 ms
- nslookup e host falharam com timeout. O ping funcionou porque usou uma resposta já guardada. Esse problema de DNS eu ainda não resolvi.

## O que eu aprendi
O VirtualBox cria uma rede privada só para a máquina virtual, no modo NAT. O IP 10.0.2.15 foi entregue pelo próprio VirtualBox, que faz o papel de roteador, e só vale dentro dela. Aprendi também a olhar o tamanho real do disco para descobrir que o arquivo veio incompleto.

## Próximo passo
Refazer o download da Kali nova com calma, e começar os comandos de terminal Linux.
