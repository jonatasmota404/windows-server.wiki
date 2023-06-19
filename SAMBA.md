# Samba

O protocolo SAMBA permite a comunicação entre sistemas Windows e Linux, permitindo o compartilhamento de arquivos e recursos de rede de forma interoperável.

## Instalação

A instalação é a mesma dos serviços anteriores, em Manage.

[Gravação de tela de 19-06-2023 17:21:24.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/680e1862-fa19-4c60-849c-29051d700ee3)

### Configuração

Agora vamos configurar o samba, pra isso vamos em Tools

#### Quota

É possível impor restrições de acesso, recursos e tamanho em pastas usando quotas.

[Gravação de tela de 19-06-2023 18:05:58.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/a7b1a1b5-24de-4194-8448-dfd74f649536)

#### Template

Você pode dar uma olhadinha também nos templates

[Gravação de tela de 19-06-2023 18:09:31.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/946b08d0-21b6-4952-9335-1df0b1f7a5a2)

### File Screens

Essa funcionalidade permite selecionar os tipos de arquivos permitidos na pasta, como imagens e vídeos, e também bloquear a execução de arquivos. Além disso, é possível utilizar modelos pré-definidos para essa configuração.

[Gravação de tela de 19-06-2023 18:14:59.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/56a532b7-94b7-4809-bd9d-6368f6d9605a)

### Reports Storage Management

Nesta seção, é possível registrar as atividades de armazenamento do servidor, o que é crucial para fins de auditoria e revisão em caso de problemas.

[Gravação de tela de 19-06-2023 18:21:42.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/e443c15e-d6ec-4102-8aca-a3ffdf707bab)

### File Management Tasks

Nesta seção, é possível visualizar todas as atividades do servidor, e atualmente está vazio, pois ninguém está utilizando-o.

![image](https://github.com/jonatasmota404/windows-server/assets/37309421/de9229d0-5530-4b3b-a5d2-1269121a40ec)

#### Criando pasta compartilhada.


[Gravação de tela de 19-06-2023 19:09:09.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/d69c42bc-f5c9-45dd-bddb-6aeaf06159dc)

Fique atento nesses detalhes:

- Enable Access-based Enumeration: Controla a visibilidade dos arquivos com base nas permissões de acesso dos usuários.
- Allow caching of share: Armazena em cache os arquivos do compartilhamento nos clientes para melhorar o desempenho.
- Encrypt Data Access : Aplica criptografia aos dados acessados no compartilhamento para proteger a confidencialidade durante a transmissão.


#### Permissões

Vamos eliminar configurações padrão: Desejamos ter controle sobre o acesso, removendo as configurações pré-definidas.

[Gravação de tela de 19-06-2023 19:14:27.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/2128efc7-ed00-4881-8e7b-c16e2b71b3e5)

#### Usuários

Agora vamos adicionar um usuário.

[Gravação de tela de 19-06-2023 19:25:45.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/cd12dcd7-ad7e-4bc6-8556-bd222198344d)

## Finalizando

Podemos adicionar uma quota

[Gravação de tela de 19-06-2023 19:27:29.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/d58080b7-8b20-4559-a045-aa9fdc843612)





