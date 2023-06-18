# IIS

 O Internet Information Services (IIS) é um serviço de hospedagem web no Windows Server, permitindo fornecer conteúdo web para clientes na internet ou rede local. É recomendado instalar os serviços um por um, evitando instalar todos de uma só vez, para facilitar o gerenciamento e familiarização com as opções de instalação de cada serviço.

## Instalação

Para instalar vamos em Manager e Server Roles. 

[Gravação de tela de 18-06-2023 11:50:59.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/4c48dcc7-adc2-4b62-9642-6f31a730f45a)

Agora vamos configurar mais alguns serviços do IIS.

[Gravação de tela de 18-06-2023 12:04:06.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/baa62f8b-c156-46f4-8c6a-72f6a31ac8e0)

#### Resumindo os serviços instalados

Recursos Comuns de HTTP:

- Conteúdo Estático: Permite servir arquivos estáticos no IIS.
- Documento Padrão: Define um documento padrão para ser carregado ao acessar o diretório raiz do site.
- Navegação de Diretórios: Permite a visualização de arquivos e pastas em um diretório.
- Erros HTTP: Configura o tratamento de códigos de erro HTTP.
- Redirecionamento HTTP: Redireciona solicitações de um URL para outro.

Monitoramento e Diagnóstico:

- Registro HTTP: Registra informações detalhadas sobre solicitações e respostas HTTP.
- Registro Personalizado: Define logs personalizados para eventos específicos do IIS.
- Ferramentas de Registro: Inclui ferramentas para análise e processamento de logs de HTTP.
- Monitor de Solicitações: Monitora solicitações em tempo real.
- Registros de ODBC: Registra dados de solicitação e resposta em um banco de dados.
- Rastreamento: Monitora informações detalhadas sobre solicitações e processamento de aplicativos.

Desempenho:

- Compactação de Conteúdo Estático: Compacta arquivos estáticos para melhorar a velocidade de carregamento.
- Compactação de Conteúdo Dinâmico: Compacta conteúdo dinâmico para melhorar o desempenho do site.

Segurança:

- Filtragem de Solicitações: Filtra e bloqueia solicitações com base em critérios específicos.
- Autenticação Básica: Fornece um nível básico de segurança para controlar o acesso a recursos protegidos.
- Suporte Centralizado a Certificados SSL: Gerencia certificados SSL de forma centralizada.
- Restrições de Endereço IP e Domínio: Restringe o acesso ao servidor IIS com base em endereços IP ou domínios específicos.
- Autorização URL: Controla o acesso a URLs específicas com base em regras de autorização.
- Autenticação Windows: Permite a autenticação usando credenciais do Windows.



