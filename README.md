O SmartReg age como um telefone SIP: tenta registrar o ramal no servidor e explica o que aconteceu.

1. **Você preenche os dados** e clica em "Testar registro". A tela abre no navegador, mas o programa roda no seu próprio computador, então o teste usa a sua rede.
2. **Ele envia um pedido de registro** (`REGISTER`) ao Proxy SIP, primeiro em TCP e depois em UDP.
3. **O servidor normalmente pede autenticação** (`401`). O app responde com uma prova calculada a partir da senha, sem enviá-la em texto aberto.
4. **Ele interpreta o retorno:**
    - aceitou: **Registrado com sucesso**
    - recusou a autenticação: **Dados incorretos**
    - time out (8 segundos): **Sem resposta**
    - outro caso: mostra o motivo, como conexão recusada ou servidor indisponível
5. **Ele mostra o resultado**, com o diagnóstico, o fluxo das mensagens e os detalhes técnicos.

Se o registro der certo, o app o remove em seguida, para não deixar um registro de teste no PABX. Ele não salva os dados digitados e se encerra sozinho segundos depois que você fecha a página.

O fluxo é: **navegador → máquina local → motor SIP → PABX**, e o resultado volta pelo mesmo caminho.

O motor segue as regras do protocolo SIP (RFC 3261) para o registro, mas faz só isso: não realiza chamadas, não testa áudio e não usa SIP com criptografia (TLS). O fluxo exibido vem das mensagens que o próprio app enviou e recebeu. Ele não captura o tráfego da rede e não salva os dados.
