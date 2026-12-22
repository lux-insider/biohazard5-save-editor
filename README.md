# BIOHAZARD 5 SAVE EDITOR

[![Versão](https://img.shields.io/github/v/release/lux-insider/biohazard5-save-editor?label=vers%C3%A3o)](https://github.com/lux-insider/biohazard5-save-editor/releases/latest)
[![Licença: freeware](https://img.shields.io/badge/licen%C3%A7a-freeware-blue)](LICENSE)
![Windows](https://img.shields.io/badge/Windows-0078D6?logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2ZmZiIgZD0iTTAgMGgxMS4zdjExLjNIMHpNMTIuNyAwSDI0djExLjNIMTIuN3pNMCAxMi43aDExLjNWMjRIMHpNMTIuNyAxMi43SDI0VjI0SDEyLjd6Ii8%2BPC9zdmc%2B)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Rust](https://img.shields.io/badge/feito%20em-Rust-orange)

![BIOHAZARD 5 SAVE EDITOR](docs/prints/banner.jpg)

Editor de save do **Resident Evil 5** para **Xbox 360** e **PC (Steam)**, em
português, inglês, francês, alemão, italiano e espanhol, com o visual do
próprio jogo. Programa nativo para Windows e
Linux, escrito em Rust com interface em Slint: não usa navegador, WebView
nem instalador.

---

## Sumário

- [Funcionalidades](#funcionalidades)
- [Capturas de tela](#capturas-de-tela)
- [Download](#download)
- [Como usar](#como-usar)
- [Assinatura do save do Xbox 360](#assinatura-do-save-do-xbox-360)
- [Segurança e integridade](#segurança-e-integridade)
- [Validação](#validação)
- [Problemas e sugestões](#problemas-e-sugestões)
- [Licença](#licença)

---

## Funcionalidades

| Recurso | Xbox 360 | PC (Steam) |
|---|:---:|:---:|
| Gold / Money e Exchange Points | ✓ | ✓ |
| Data do save | ✓ | ✓ |
| Editor em seis idiomas (menu Idioma) | ✓ | ✓ |
| Roupas, filtros de tela, munição infinita, arquivos e Figuras | ✓ | ✓ |
| Figuras extras (menu Extra Figures) | só as 7 a 10, com a DLC | ✓ (as 10) |
| Roupa em uso do Chris e da Sheva | ✓ (as quatro de DLC, com a DLC) | — |
| Munição infinita na Px4 e nas Samurai Edge do Wesker e do Barry (esta com a DLC) | ✓ (com a TU5) | — |
| Slots do Chris e da Sheva | ✓ | ✓ |
| Melhorias das 18 armas, até o limite de cada uma | ✓ | ✓ |
| Arma equipada (a marca E) do Chris e da Sheva | ✓ | ✓ |
| Liberar as 18 armas na loja do jogo | ✓ | ✓ |
| Inventário do baú | ✓ 54 espaços | ✓ 54 espaços |
| Tesouros do baú | ✓ os 50 do jogo | ✓ os 50 do jogo |
| Perfil (XUID), Device ID e gamertag | ✓ | — |
| Save do jogo sem atualização (disco, sem a TU5) | ✓ | — |
| Nome do save no dashboard | ✓ | — |
| Steam ID | — | ✓ |
| Assinatura do pacote | ✓ automática | não se aplica |

**Abas do editor**

| Aba | O que oferece |
|---|---|
| **Save** | Faixa com o logo do jogo, Chris e Sheva da arte do The Mercenaries ao fundo, nome do save, Gold, Exchange Points, data, perfil com gamertag, pasta correta no pendrive e o estado da integridade (checksum, hashes e assinatura). |
| **Desbloqueios** | Roupas do Chris e da Sheva e filtros de tela, com as imagens do jogo, munição infinita das 19 armas (com o ícone de cada uma), os 12 arquivos da Biblioteca, as 46 Figuras e as Figuras extras (as 10 no PC; no Xbox 360, as 7 a 10, com a DLC). No Xbox 360, também a roupa em uso do Chris e da Sheva e a munição infinita da Px4 e das Samurai Edge. A lista **Loja** mostra as 23 armas da loja do jogo (com as especiais), com o ícone, o preço em ₦ e quando o jogo libera cada uma, para pôr à venda arma por arma. |
| **Personagens** | Os 9 slots do Chris e da Sheva, os dois à vista, no visual do inventário do jogo, cada um centrado embaixo do retrato. O Arco longo fica só com a Sheva e a Metralhadora giratória só com o Chris. Arrastar e soltar move, junta, combina (ervas, munição na arma dela) ou troca, inclusive entre o Chris e a Sheva, com as regras do jogo; clique direito tem os atalhos (Encher, Equipar, Dar, Mandar para o baú, Esvaziar); a roda do mouse muda a quantidade; Delete esvazia e Ctrl+Z volta o último passo. Com o slot escolhido, é só digitar a quantidade; o painel lembra o último slot ao trocar de aba. No painel, as armas vêm por tipo (Pistola, Metralhadora, Escopeta, Fuzil, Magnum, Lançadores, Granada, Especial), todas à vista, e clicar no item já o põe no slot, com a quantidade com que o jogo dá o item (na arma, o pente cheio). Melhorias de cada arma, com a seta dourada do jogo subindo na linha sob o mouse e no slot; ao melhorar a capacidade, a quantidade sobe para o pente cheio do novo nível. A Px4 e as duas Samurai Edge (a do Wesker e a do Barry) entram com o pente cheio da ficha do jogo (25, 15 e 30). |
| **Inventário** | O baú com as casas e o cursor do jogo, com o número numa faixa embaixo de cada ícone (branco, verde no limite e o ∞ verde), todos os espaços à vista, com as abas Inventário (com filtro por categoria) e Tesouros (com "Colocar todos"; no painel, Objetos e Gemas). Arrastar e soltar, clique direito (Para o Chris, Para a Sheva, Encher, Esvaziar), roda do mouse, Delete e Ctrl+Z, como na aba Personagens. O painel acompanha a aba e lembra o último espaço de cada uma. Do baú para o slot, o item leva no máximo o limite do jogo e o resto fica no baú. |

O catálogo cobre os **407 registros de item** do jogo, com nome oficial,
descrição e os **174 ícones originais** do RE5 e das DLCs.

> **Munição infinita:** depois de desbloquear as armas na aba Desbloqueios,
> ative o modo no jogo antes de começar a campanha: no menu principal, entre em
> **Ajustes especiais** → **Munição infinita** e deixe
> **Modo munição infinita** em **SIM**.
>
> | 1. Ajustes especiais | 2. Munição infinita | 3. Modo munição infinita: SIM |
> |---|---|---|
> | ![Menu principal com Ajustes especiais](docs/prints/menu-ajustes-especiais.jpg) | ![Ajustes especiais com Munição infinita](docs/prints/ajustes-municao-infinita.jpg) | ![Modo munição infinita em SIM](docs/prints/municao-infinita-sim.jpg) |

---

## Capturas de tela

| | |
|---|---|
| ![Tela inicial](docs/prints/inicio.jpg) | ![Aba Save](docs/prints/save-novo.jpg) |
| ![Personagens](docs/prints/personagens.jpg) | ![Inventário](docs/prints/inventario.jpg) |
| ![Munição infinita](docs/prints/desbloqueios-municao.jpg) | ![Figuras na aba Desbloqueios](docs/prints/desbloqueios-figuras.jpg) |
| ![Save de PC (Steam)](docs/prints/pc-steam.jpg) | ![Tesouros](docs/prints/tesouros.jpg) |
| ![Melhorias das armas](docs/prints/melhorias.jpg) | ![Loja na aba Desbloqueios](docs/prints/desbloqueios-loja.jpg) |
| ![Menu de idiomas](docs/prints/idiomas.jpg) | ![Editor em inglês](docs/prints/personagens-ingles.jpg) |

As capturas usam saves reais do Xbox 360 e da Steam, com o perfil e os IDs
trocados por zeros.

---

## Download

Baixe a versão mais recente na página de
[**Releases**](https://github.com/lux-insider/biohazard5-save-editor/releases/latest).

| Arquivo | Sistema |
|---|---|
| `BIOHAZARD5-SAVE-EDITOR-<versão>-windows-x86_64.zip` | Windows 10 e 11 (64 bits) |
| `BIOHAZARD5-SAVE-EDITOR-<versão>-linux-x86_64.tar.gz` | Linux x86_64 |
| `SHA256SUMS.txt` | hashes para conferir os downloads |

Descompacte a pasta inteira. No Windows não é preciso instalar nada, e o
programa não depende do Visual C++ Redistributable. No Linux, o programa usa
as bibliotecas GTK 3 e fontconfig, que já vêm nas distribuições com área de
trabalho.

```
BIOHAZARD 5 SAVE EDITOR/
├── BIOHAZARD 5 SAVE EDITOR.exe   (Linux: biohazard5-save-editor)
├── LEIA-ME.txt                   guia rápido
├── LICENSE
├── AVISOS-DE-TERCEIROS.txt       bibliotecas de código aberto usadas e as licenças delas
├── console/                      lugar opcional do kv.bin do seu console
└── backups/                      cópias do save antes de cada gravação, por perfil ou conta
```

---

## Como usar

1. **Faça backup do save.** No Xbox 360, copie a pasta `Content` inteira do
   pendrive ou do HD.
2. Abra o programa e clique em **Escolher arquivo**, ou arraste o save para a
   janela:
   - **Xbox 360:** `Content\<perfil>\434307D4\00000001\savedata.bin`
   - **PC (Steam):** `Steam\userdata\<conta>\21690\remote\savedata.bin`
     (no Linux, `~/.steam/steam/userdata/<conta>/21690/remote/`). O diálogo já
     abre nessa pasta quando a Steam está instalada.
3. Faça as alterações e clique em **Salvar arquivo** ou **Salvar como…**.
4. No Xbox 360, devolva o save para a **mesma pasta**. Se você trocou o perfil
   (XUID), use a pasta do perfil novo, mostrada na aba Save.

A plataforma do save é detectada sozinha.

---

## Assinatura do save do Xbox 360

O save do Xbox 360 é um pacote assinado. O editor sempre grava o pacote
assinado e pronto para o console, escolhendo a chave nesta ordem:

1. `console/kv.bin` ao lado do programa (o keyvault do seu console);
2. o keyvault embutido, numa compilação pessoal GOLD (ver
   [Compilação](#versão-gold-uso-pessoal));
3. a **chave interna** do programa, sempre disponível.

O `kv.bin` é **opcional**. Ele é a identidade do seu console: não
compartilhe.

---

## Segurança e integridade

- **Gravação segura:** o save é gravado numa cópia temporária, lido de volta e
  conferido; só então substitui o original. Se algo falhar, o original fica
  intacto.
- **Backup automático** do arquivo anterior na pasta `backups/`, numa pasta
  para cada perfil do Xbox ou conta do PC, com a data e a hora no nome. Ficam
  as 10 cópias mais novas de cada save.
- **Restaurar backup:** no menu Arquivo, "Restaurar backup…" põe uma dessas
  cópias de volta no lugar; o save substituído também é guardado.
- **Arquivo alterado por fora:** se outro programa (ou o jogo) gravar no save
  depois que ele foi aberto, o editor pergunta antes de gravar por cima.
- **Conferência completa** depois de gravar: checksum do jogo, hashes SHA-1 do
  pacote e assinatura.
- **Validação na abertura:** só aceita saves do Resident Evil 5 (Title ID
  `434307D4`) em pacotes CON; outros arquivos recebem uma mensagem clara.
- **Edições restritas ao que o jogo aceita:** cada slot oferece só itens
  válidos; itens que travam o jogo (chaves das fases) não são oferecidos, e o
  conteúdo de DLC é só para consulta.
- **Privacidade:** o perfil do Xbox é apenas lido; o editor guarda somente a
  gamertag associada ao XUID.
- **Compilação endurecida:** nenhum `unsafe` no código do editor, checagem de
  estouro de inteiros e RELRO completo no Linux.

---

## Validação

- **Testes automáticos**, cobrindo checksum das
  duas plataformas, hashes e assinatura do pacote, recusa de arquivos
  inválidos, gravação segura, catálogo de itens e textos.
- **Validado no console:** saves editados e reassinados carregam normalmente
  no Xbox 360, com os itens no jogo.
- **Validado no PC:** num save real da Steam, os valores editados aparecem no
  jogo, e gravar sem alterações devolve o arquivo idêntico byte a byte.

Os detalhes de cada versão estão no [CHANGELOG](CHANGELOG.md).

---

## Problemas e sugestões

Erros e ideias são bem-vindos nas [issues](https://github.com/lux-insider/biohazard5-save-editor/issues/new/choose),
com um modelo para cada caso. Para falhas de segurança, veja o
[SECURITY.md](SECURITY.md).

---

## Licença

Freeware de código fechado: o programa é gratuito para uso pessoal, e o
código-fonte não é distribuído. Os termos estão no [LICENSE](LICENSE).

O programa usa bibliotecas de código aberto; os avisos de licença delas vão
junto do programa, no arquivo `AVISOS-DE-TERCEIROS.txt`.

A interface usa o [Slint](https://slint.dev) sob a Slint Royalty-free License;
o selo *Made with Slint* aparece na janela "Sobre", como a licença exige.

*Resident Evil 5* / *BIOHAZARD 5* © CAPCOM CO., LTD. As imagens, texturas,
fontes, ícones e textos do jogo pertencem à Capcom. Projeto de fã, gratuito e
sem fins lucrativos, sem ligação com a Capcom ou a Microsoft.

[![Made with Slint](https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg)](https://slint.dev)
