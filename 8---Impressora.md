# Impressora

Neste tópico, vamos instalar e configurar impressoras no windows server.

## Instalação

Siga a instalação padrão de serviços.

[Gravação de tela de 22-06-2023 12:38:32.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/40a2e53f-21a5-41c0-8f72-b047a5c50089)

## Configuração

[Gravação de tela de 22-06-2023 12:55:15.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/a38fe52b-f1a2-4bb4-bb53-21b7aca768fe)

No menu "Print Servers", você pode migrar servidores de impressão existentes. Nesse menu, você encontrará os seguintes componentes:
- Drivers: Drivers específicos para o servidor de impressão.
- Forms: Opções de papel disponíveis para impressão.
- Ports: Portas associadas a cada impressora.
- Prints: Lista de impressoras disponíveis.

## Adicionando impressoras

Aqui vamos adicionar a impressora pelo ip dela, mas eu não tenho impressora aqui, então fica para fins didáticos.

[Gravação de tela de 22-06-2023 13:05:43.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/1e842a6e-929a-4355-afa5-ed300d51441f)

## Drivers

[Gravação de tela de 22-06-2023 13:15:29.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/5013c6ce-d5b3-492d-883d-a4b04b15867a)

Essa parte mostra todos os drivers. Tire um tempo e escolha a adequada para você.

## Compartilhando

[Gravação de tela de 22-06-2023 13:18:32.webm](https://github.com/jonatasmota404/windows-server/assets/37309421/9dd697ff-b22f-4fe2-b2dc-f256c8410973)

Após a instalação, verifique se a opção "Render print jobs on client computers" está habilitada, pois isso permitirá que a impressora fique disponível para impressão nos computadores clientes, reduzindo a carga na rede. Normalmente, essa opção já vem marcada, mas caso não esteja, certifique-se de marcá-la.

