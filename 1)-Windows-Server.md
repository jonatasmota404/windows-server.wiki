Bem vindo ao tutorial de configuração do windows server.

## Instalação
Neste tutorial, vamos nos ater mais a configuração. Então, baixe o a [ISO](https://archive.org/download/windowsserver2016datacenterevalenus14393refresh_202003/Windows_Server_2016_Datacenter_EVAL_en-us_14393_refresh.ISO) do windows server 2016. E siga a instalação normal. Neste tutorial vamos seguir com e versão com interface gráfica, então não esqueça de selecionar essa opção. Leia atentamente cada passo.

## Configurações iniciais.
Após a instalação do Windows Server 2016 vamos fazer os primeiros ajustes.

### Server Manager

Vamos abrir o server manager para realizar todas as configurações e instalações de serviços.

[tela1.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/ea39d439-6513-4407-910e-4425c70b1518)

Esse é o dashboard principal, onde mostra todos os serviços instalados.

No canto superior direito mostra as 4 opções principais
- Manage: Adiciona/Remove regras e serviços.
- Tools: Configuração das ferramentas.
- View: Ajuste de tamanho da tela.
- Help: Como o nome já diz é ajuda.

### Local server

Nesta parte, ajustaremos alguns detalhes do nosso servidor local como o nome do servidor.
![image](https://github.com/jonatasmota404/windows-server/assets/37309421/9799bebf-b582-4999-8366-68fca1f9c575)

### Configurando nome do servidor
É uma boa prática alterar o nome do servidor, pois além de ficar mais fácil de identificar ajuda no gerenciamento.

Passos:
- clique em computer name.
- clique em change.
- coloque o nome que deseja.
- clique em ok e reinicie.

[Gravação de tela de 18-06-2023 09:14:37.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/fd0f4b7d-0d55-4cf7-bd6e-ff40b94126cc)

### Time Zone
Verifique se seu timezone está no horário de Brasília.

[Gravação de tela de 18-06-2023 10:56:07.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/ce95e2af-44bb-4b0f-8d98-20f19042d82b)


### Acesso remoto

Por questões de segurança é melhor deixar desabilitado, pois o acesso é apenas para outras máquinas windows server.

[Gravação de tela de 18-06-2023 10:06:53.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/7a14e811-5c3e-461c-a877-728aa5f27c73)

### Configurando Ip do servidor

Agora vamos configurar para o IP ser estático. Para isso, vamos desabilitar o modo DHCP

[Gravação de tela de 18-06-2023 10:22:46.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/89e09d10-dce8-4ff5-980a-091600973bad)

Digite ipconfig no terminal powershell e verifique as informações lá.
Para o IP:

- Endereço IP: 10.0.0.15 (Identificador único do dispositivo na rede).

- Máscara de sub-rede: 255.0.0.0 (Determina a divisão da rede em sub-redes menores).

- Gateway padrão: 10.0.0.1 (Endereço IP do roteador de entrada/saída da rede local).

Para o DNS:

- Servidor DNS preferencial: 127.0.0.1 (Primeira opção de resolução de nomes de domínio).

- Servidor DNS alternativo: 1.1.1.1 (Opção secundária para resolução de nomes de domínio).


## Features

Vamos instalar algumas features básicas que irão nos ajudar no futuro.

### PowerShell

No meu caso já veio instalado por padrão, mas caso o seu não tenha vindo instalado siga os passos a seguir:


[Gravação de tela de 18-06-2023 10:40:09.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/569b6896-9462-4aa1-a2a6-616ebc5c939e)

### Backup

Agora vamos instalar o windows server backup. Uma ferramenta que irá ser bastante útil pois irá criar backups automáticos.

[Gravação de tela de 18-06-2023 10:45:15.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/66a36b10-f04d-4eef-b60d-2802f94c0eeb)

Ao fim, reinicie a máquina.





