# Segurança

## Versões com suporte

Só a [versão mais recente](https://github.com/lux-insider/biohazard5-save-editor/releases/latest)
recebe correções.

## Como relatar uma falha de segurança

**Não abra uma issue pública.** Use a aba
[**Security → Report a vulnerability**](https://github.com/lux-insider/biohazard5-save-editor/security/advisories/new)
do repositório: o relato fica privado até a correção sair.

Conte o que acontece, como repetir e, se possível, envie um arquivo de exemplo.
**Nunca envie o `kv.bin`.** Um save leva a sua gamertag e o seu XUID.

A resposta vem em até 7 dias.

## O que o programa faz com os seus dados

- **Não acessa a internet.**
- **Só altera o save que você abrir.**
- **Faz uma cópia antes de gravar,** na pasta `backups` do programa. Se ela não
  aceitar gravação, a cópia vai para:
  - Windows: `%APPDATA%\re5-save-editor-360-pc\backups`
  - Linux: `~/.local/share/re5-save-editor-360-pc/backups`
- **Gamertag (Xbox 360):** se o perfil do dono do save estiver na pasta padrão
  ao lado dele, o programa lê só a gamertag e guarda o par XUID → gamertag em
  `gamertags.json`, na pasta de dados do programa.
- **`kv.bin` (opcional):** fica na pasta `console` do programa, serve apenas
  para assinar o save e nunca é copiado para outro lugar.
