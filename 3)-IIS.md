# IIS

 O Internet Information Services (IIS) é um serviço de hospedagem web no Windows Server, permitindo fornecer conteúdo web para clientes na internet ou rede local. É recomendado instalar os serviços um por um, evitando instalar todos de uma só vez, para facilitar o gerenciamento e familiarização com as opções de instalação de cada serviço.

## Instalação

Para instalar vamos em Manager e Server Roles. 

[Gravação de tela de 18-06-2023 11:50:59.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/4c48dcc7-adc2-4b62-9642-6f31a730f45a)

Agora vamos configurar mais alguns serviços do IIS.

[Gravação de tela de 18-06-2023 12:04:06.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/baa62f8b-c156-46f4-8c6a-72f6a31ac8e0)

### Resumindo os serviços instalados

#### Recursos Comuns de HTTP:

- Conteúdo Estático: Permite servir arquivos estáticos no IIS.
- Documento Padrão: Define um documento padrão para ser carregado ao acessar o diretório raiz do site.
- Navegação de Diretórios: Permite a visualização de arquivos e pastas em um diretório.
- Erros HTTP: Configura o tratamento de códigos de erro HTTP.
- Redirecionamento HTTP: Redireciona solicitações de um URL para outro.

#### Monitoramento e Diagnóstico:

- Registro HTTP: Registra informações detalhadas sobre solicitações e respostas HTTP.
- Registro Personalizado: Define logs personalizados para eventos específicos do IIS.
- Ferramentas de Registro: Inclui ferramentas para análise e processamento de logs de HTTP.
- Monitor de Solicitações: Monitora solicitações em tempo real.
- Registros de ODBC: Registra dados de solicitação e resposta em um banco de dados.
- Rastreamento: Monitora informações detalhadas sobre solicitações e processamento de aplicativos.

#### Desempenho:

- Compactação de Conteúdo Estático: Compacta arquivos estáticos para melhorar a velocidade de carregamento.
- Compactação de Conteúdo Dinâmico: Compacta conteúdo dinâmico para melhorar o desempenho do site.

#### Segurança:

- Filtragem de Solicitações: Filtra e bloqueia solicitações com base em critérios específicos.
- Autenticação Básica: Fornece um nível básico de segurança para controlar o acesso a recursos protegidos.
- Suporte Centralizado a Certificados SSL: Gerencia certificados SSL de forma centralizada.
- Restrições de Endereço IP e Domínio: Restringe o acesso ao servidor IIS com base em endereços IP ou domínios específicos.
- Autorização URL: Controla o acesso a URLs específicas com base em regras de autorização.
- Autenticação Windows: Permite a autenticação usando credenciais do Windows.

### Teste Localhost:

[Gravação de tela de 18-06-2023 12:13:24.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/9dba828f-d22d-4d95-a4e8-af5666326277)

## Modificar Site:

Vamos adicionar um site ao nosso servidor.

[Gravação de tela de 18-06-2023 12:24:13.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/f4c1bbb5-ca1e-4277-b12e-b16ae59bb6b6)

## Adicionar outro site

Agora vamos adicionar outro site de teste.

[Gravação de tela de 18-06-2023 12:35:00.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/781b4c85-e732-4201-97d1-b66c6965d16a)

## Configurando firewall para acessar de fora.

[Gravação de tela de 18-06-2023 12:41:29.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/84d721b8-d049-4844-9e16-f82ad7128ca5)

## SSL
Agora vamos criar o certificado ssl

[Gravação de tela de 18-06-2023 12:48:32.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/1ecaf08b-b46e-4d7f-8736-67173157e6f7)

### Aplicando SSL

[Gravação de tela de 18-06-2023 12:51:19.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/6a3154c5-2b68-471f-a892-00b85e6eb96f)



