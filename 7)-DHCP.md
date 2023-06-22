# DHCP

O DHCP é um protocolo de rede que atribui automaticamente configurações IP, como endereço IP, máscara de sub-rede, gateway e servidores DNS, para dispositivos em uma rede local, simplificando a configuração e gerenciamento de endereços IP.

## Instalação

[Gravação de tela de 22-06-2023 09:36:54.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/f66a368f-19ff-43c6-a250-1e32a46dd430)

Após a instalação clique em "Complete DHCP configuration"

[Gravação de tela de 22-06-2023 09:43:47.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/2fb8e87a-3cd9-4f65-8b80-a5034d099e08)

É necessário ativar corretamente o DHCP e, caso apareça uma mensagem de erro na tela, desde que o nome "Done" esteja visível, está tudo bem. Feche e verifique se está funcionando, se você vir "Running", está tudo bem.

[Gravação de tela de 22-06-2023 09:45:32.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/be77093d-595b-45cd-b006-39ec541fa84b)

## Configuração

Agora vamos em Tools 

[Gravação de tela de 22-06-2023 10:09:19.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/a745746e-bcc4-4b8f-ac66-4fd8cffad026)

Para iniciar, vamos clicar em "New Escop" para explicar o que é um "escopo". Um escopo é um espaço designado para algo, e nesse caso será o intervalo de endereços IP que iremos configurar. Ao criar um escopo, selecionamos o intervalo de endereços. Ao clicar nessa opção, você verá dois campos: o nome do seu escopo e a descrição.

[Gravação de tela de 22-06-2023 10:16:15.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/acae8156-0f40-4c9e-9492-ec7a8db74f07)
Antes de prosseguir, vamos considerar alguns detalhes importantes:

É necessário pensar em termos administrativos, por exemplo:

- Quantos endereços IP devemos destinar para os servidores?
- Quantos endereços IP devemos destinar para os computadores da empresa?

É importante ter clareza sobre onde cada dispositivo estará localizado, para evitar problemas futuros ao realizar novas configurações.

Também escolheremos uma classe de endereço IP pouco comum, a classe B, para facilitar nossa identificação.

Com base nisso, pensando dessa maneira:

- Destinaremos os endereços IP de 192.168.2.50 a 192.168.2.250 para nossos clientes.
- Reservaremos os primeiros 50 endereços IP para nossos servidores.
- Também definiremos o tamanho que será propagado, sendo 24 indicando que a parte final do endereço IP será variável.

Lembrando que o tamanho está relacionado às regras dos octetos.

## Tempo

Ao configurar o DHCP, é necessário definir a duração dos endereços IP. Isso é importante para garantir a dinamicidade dos IPs, permitindo que sejam renovados automaticamente após um determinado período. Em ambientes de alta rotatividade, é recomendado que os IPs mudem frequentemente para evitar problemas de escassez ou gargalos. Na rede empresarial, é comum congelar o IP dos funcionários por uma semana, enquanto em ambientes como shoppings, o tempo de duração pode ser menor.

[Gravação de tela de 22-06-2023 10:24:21.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/8446dd3f-3de0-40b0-9903-34ed10189ce7)

Continue as configurações

![image](https://github.com/jonatasmota404/windows-server/assets/37309421/7c289ee5-a6f8-4865-aedf-9c6684bcc055)

## Router

Agora vamos configurar o gateway.

O gateway é responsável por intermediar a conexão entre os dispositivos conectados. No nosso caso, o gateway será o primeiro IP da faixa reservada para os servidores, que é o 192.168.2.1. Ele atuará como nosso portão de entrada.

[Gravação de tela de 22-06-2023 10:30:07.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/03c451eb-53a0-4fbb-8190-62c5a0cf5ee9)

## DNS

DNS é um sistema que associa nomes de domínio a endereços IP. Configuramos nosso DNS para usar nosso próprio IP e o IP da Cloudfare, permitindo controle e filtragem das consultas.


[Gravação de tela de 22-06-2023 10:32:51.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/06e4bddc-a355-42d2-898e-e555e39c21a2)

Agora continue, siga com next até finalizar.

## Exceções 

A função de "Reservation" permite fazer uma exceção para dispositivos que são difíceis de configurar, como uma impressora. Ao clicar na aba "Reservations" e preencher campos como nome, IP e MAC, podemos definir configurações específicas para esses dispositivos. É possível deixar os tipos de suporte no padrão DHCP e BOOTP, que são métodos para entregar IPs. Após adicionar a reserva, ela ficará visível.


[Gravação de tela de 22-06-2023 10:50:13.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/e7123db9-11c0-4c8a-9d5d-19a6aac2e308)


## Verificando as conexões


[Gravação de tela de 22-06-2023 10:54:15.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/5be5f222-086e-43b0-b95b-80ea1e2edef2)

Na visualização, será possível ver os dispositivos conectados de acordo com a faixa de rede que configuramos.

## Estatística

Podemos configurar o servidor DHCP para atualizar automaticamente as estatísticas em intervalos regulares. Vamos definir para renovar as estatísticas a cada 8 horas. Para isso, clique com o botão direito em "IPV4", selecione "Properties" e siga as instruções abaixo.


[Gravação de tela de 22-06-2023 10:57:29.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/7a0c7e7c-d488-4462-a9a4-d25c95320260)

Você pode obter uma visão geral ao clicar em "Display Statistics".

[Gravação de tela de 22-06-2023 11:00:40.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/6c02d4b4-607c-46b6-9360-ff1ff0088470)

## Status

Agora vamos ver se está tudo funcionando.

[Gravação de tela de 22-06-2023 11:02:07.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/7130030e-3cd7-4b25-8660-66d6be6457ae)

