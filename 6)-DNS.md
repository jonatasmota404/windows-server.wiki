# DNS

DNS é um sistema que traduz nomes de domínio em endereços IP, permitindo que os dispositivos se conectem aos recursos e serviços na Internet. Ele atua como um diretório de tradução de nomes para números.

## Instalação.

Para a instalação, basta seguir o básico no Manage.

[Gravação de tela de 20-06-2023 15:42:15.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/3b11345a-9114-43e9-8f8d-d67e5386d4f7)

## Configuração

Primeiro vamos fazer a configuração de networking.

[Gravação de tela de 20-06-2023 15:53:31.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/bba79ebe-3653-494a-ba60-91b9c8407e9d)

## DNS Manager

Ao acessar o DNS nas ferramentas, podemos observar o seguinte:
- Forward Lookup Zone: Configura o mapeamento de nomes de domínio para endereços IP.
- Reverse Lookup Zones: Permite pesquisar o nome de domínio correspondente a um endereço IP.
- Trust Points: Estabelecem confiança entre domínios para delegação de autoridade na resolução de nomes.
- Conditional Forwarders: Encaminham solicitações para servidores DNS específicos com base em condições definidas.
- Root Hints: Fornecem informações de servidores de nomes de domínio de alto nível quando o servidor DNS não tem as informações em cache.
- Forwarders: Servidores DNS para encaminhamento de consultas não resolvidas internamente.

[Gravação de tela de 20-06-2023 16:06:10.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/cf2ef57e-5353-4967-9ec9-b759f474279a)


## Forward Lookup Zone

[Gravação de tela de 20-06-2023 16:16:04.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/cc8359d4-9388-4634-81b8-50cf40dfef22)

