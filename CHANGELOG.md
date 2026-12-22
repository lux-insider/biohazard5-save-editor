# Histórico de versões

Todas as mudanças relevantes do BIOHAZARD 5 SAVE EDITOR, da mais nova para a
mais antiga. As versões seguem o [Versionamento Semântico](https://semver.org/lang/pt-BR/).

---

## 1.3.0 — 2026-12-22

Roupas e Figuras extras das DLCs no Xbox 360, e roupas e filtros com as imagens
do jogo.

- **Itens de DLC no Xbox 360:** a aba Desbloqueios ganhou, no save do Xbox, as
  Figuras extras 7 a 10 e a roupa em uso do Chris e da Sheva, com as quatro
  das DLCs. O editor lê no save as marcas dos pacotes que já estiveram
  instalados e só libera o que é de cada um; sem a marca, ou sem a TU5, a opção
  fica apagada, com o aviso do que falta. As figuras e as roupas Warrior e
  Business foram testadas no console, com a DLC instalada.
- **Roupas como no jogo:** as listas do Chris e da Sheva mostram cada roupa com
  a imagem da tela COSTUME SELECT. No Xbox 360, a mesma tela escolhe a roupa em
  uso; usar uma roupa do jogo base já a libera, e bloquear a que está em uso
  volta para a BSAA.
- **Filtros com imagem:** os quatro filtros aparecem com as imagens da tela
  FILTER SELECT do jogo.
- **Seletor do jogo:** a mancha vermelha da opção escolhida passa a ter o
  recorte, o tamanho (300 x 32) e o vermelho escuro dos layouts do jogo, e pulsa
  como nele. Antes o vermelho era mais claro e, nas listas, a mancha era a das
  linhas largas, esticada.
- **Munição infinita em mais três pistolas (Xbox 360):** Px4, Samurai Edge do
  Wesker e, com a DLC, a do Barry, que o jogo não tem na lista dele, entram na
  lista Munição infinita, com o ícone. Vale para a arma que está com o Chris ou
  a Sheva. O ∞ foi testado no console: continua depois de reiniciar e de um
  capítulo para o outro.
- **Slots como no inventário da partida:** o brilho do cursor fica embaixo do
  ícone, do número e do E, os slots 2, 4, 6 e 8 mostram as setas do jogo e a
  arte tem a largura inteira.
- **Figuras com imagem:** as Figuras e as Figuras extras aparecem com as
  cápsulas do menu do jogo; a que está bloqueada fica apagada.
- **Painel EDITAR SLOT:** acompanha a aba. Cada uma (Personagens, Inventário e
  Tesouros) lembra o espaço escolhido e, na primeira vez, já abre no primeiro
  com item. A quantidade entra enquanto se digita, também direto no slot, sem
  clicar no campo; o botão APLICAR saiu.
- **Aba Save:** Chris e Sheva da tela COSTUME SELECT no lugar da arte antiga,
  clara demais.
- **Regras do jogo ao mexer nos itens:** arma nova entra com o pente cheio, como
  na compra (a Ithaca com 6 e a M3 com 5; antes, 5 e 4); cartucho de outro tipo
  troca o tipo do lança-granadas; o baú junta até 999 por espaço e não empilha
  coletes. Digitar a quantidade continua valendo até 32.767.
- **Correção:** ao trocar de idioma com um save do Xbox aberto, o nome da chave
  no rodapé também muda.
- **Correção:** Warrior e Business, que vêm do pacote da DLC, deixam de poder
  ser marcadas na lista de roupas compradas do Xbox.

## 1.2.0 — 2026-12-22

O editor em seis idiomas e a tela inicial mais nítida.

- **Idiomas:** o editor agora fala português, inglês, francês, alemão,
  italiano e espanhol. O idioma se escolhe no menu Idioma, troca na hora
  (mesmo com um save aberto) e fica guardado; na primeira vez, o editor abre
  no idioma do sistema, ou em inglês se o idioma do sistema não for um dos
  seis. Fora do português, os nomes e descrições dos itens e os nomes de
  roupas, filtros, arquivos e figuras são os textos oficiais do jogo naquele
  idioma (`ferramentas/idiomas_jogo.py` tira os dos itens da tabela de itens
  e do mes_item do jogo). Os textos do próprio editor ficam em `lang/`, um
  `.po` por idioma, mantidos por `ferramentas/idiomas.py`.
- **Tela inicial na Noto Sans Mono:** o menu e os textos de ajuda da tela
  inicial (antes de abrir um save) saem da máquina de escrever do jogo, que
  serrilhava, para a Noto Sans Mono do resto do editor. "ESCOLHER ARQUIVO"
  continua na serifada do jogo.
- **Tela inicial sem serrilhado:** a imagem de título do jogo (1280 x 720)
  cobre a janela ampliada, e o Slint amplia sem filtro, o que serrilhava o
  logo BIOHAZARD; agora ela tem cópias já ampliadas com filtro para 100%,
  125% e 150%. O brilho de "ESCOLHER ARQUIVO" e as setas também ganham
  cópias em cada escala.

---

## 1.1.0 — 2026-11-26

Personagens e Inventário no visual do jogo, menos cliques, Loja arma por arma
e o save do jogo sem atualização.

- **Abas Personagens e Inventário no visual do jogo:** os slots do
  Chris e da Sheva aparecem juntos, cada um embaixo do retrato, com as placas,
  os anéis, o quadro da arma equipada e o brilho de seleção do inventário do
  jogo; o número fica verde quando chega no limite, como no jogo. O baú usa
  as casas, o cursor roxo e a plaqueta de nome da tela Organize e mostra os
  54 espaços (e os 50 tesouros) sem barra de rolagem.
- **Menos cliques:** arrastar e soltar move, junta, combina (erva
  verde + verde, verde + vermelha, munição na arma dela) ou troca os itens,
  com as regras do jogo; clique direito abre os atalhos; a roda do mouse muda
  a quantidade (com Shift, de 10 em 10); Delete esvazia o slot escolhido e
  Ctrl+Z volta o último passo. No painel, clicar no item já o põe no slot,
  com a quantidade com que o jogo dá o item, e Enter no campo da quantidade
  grava como o APLICAR.
- **Painel EDITAR SLOT sem rolagem:** a classe Arma vem dividida por
  tipo (Pistola, Metralhadora, Escopeta, Fuzil, Magnum, Lançadores, Granada,
  Especial) e os tesouros em Objetos e Gemas; a grade mostra só os ícones, o
  grupo inteiro à vista, com o nome embaixo. Os botões
  APLICAR, ESVAZIAR e EQUIPAR ficam numa linha só.
- **Grade de escolha nítida:** todos os grupos usam o mesmo tamanho,
  com o ícone num tamanho exato do atlas (44 px; só um grupo que não caiba usa
  40, 36 ou 32), sem o desenho torto da redução pelo pixel mais próximo. A
  seleção fica dentro do quadradinho, sem cobrir os vizinhos.
- **Capacidade atualiza a quantidade:** ao melhorar a capacidade de
  uma arma, o número do slot ou do baú sobe para o pente cheio do novo nível
  (na M92F, 10, 13, 16… até 100); voltando um nível, só baixa se passar do
  pente menor.
- **EDITAR SLOT sem descrições:** a descrição, a ficha e as
  observações do item saem do painel; o texto mudava a altura e encolhia a
  grade de escolha, que agora fica sempre do mesmo tamanho.
- **Colete e bastão de choque com quantidade fixa:** como no jogo
  (que dá 1 de cada), o editor grava 1 e não deixa mudar; não aparece número
  no slot nem no baú.
- **Slots centrados e fundo do Inventário:** os slots do Chris e da
  Sheva ficam centrados embaixo de cada retrato; a aba Inventário ganha a foto
  da caixa de itens com as células, veias e redes do jogo na janela inteira.
- **Retratos sem seleção:** o contorno vermelho e o clique nos
  retratos saem; eles escolhiam qual grade aparecia, e agora as duas ficam
  sempre à vista.
- **Save do jogo sem atualização:** o editor abre o save do Xbox
  gravado pelo jogo do disco, sem a TU5 (o savedata.bin menor, de 19.392
  bytes), edita e grava no mesmo tamanho. A aba Save mostra "jogo sem
  atualização" e avisa que a Samurai Edge do Barry não funciona nesse jogo.
- **Aba Save mais simples:** saem os botões COPIAR DE OUTRO SAVE,
  VOLTAR IDS, LER PERFIL e RENOMEAR.
- **Letra Noto Sans Mono:** os textos do editor passam para a Noto Sans
  Mono (os títulos e as abas continuam na letra do jogo; o número amarelo do
  Gold e dos pontos, na máquina de escrever).
- **Abas com fundo:** Desbloqueios, Personagens e Inventário mostram a
  foto da caixa de itens com as células, veias e redes do jogo, com os painéis
  translúcidos (o EDITAR SLOT também); na aba Personagens os slots ficam
  direto sobre a arte da janela, sem quadro escuro em volta.
- **Janela grande sem esticar:** com a janela maximizada, as telas
  ficam com a largura da janela normal, centralizadas, e o fundo cobre o resto
  sem deformar.
- **Loja arma por arma:** a aba Desbloqueios ganha a lista Loja com
  as 23 armas da loja do jogo (as 18 e as especiais), cada uma com o ícone, o
  preço em ₦ e quando o jogo libera (capítulo; a Gatling e o Longbow com a
  VZ61 e a S75 no máximo; a M93R, a Hydra e a M500 com a M92F, a Ithaca e a
  M29 no máximo); dá para pôr à venda uma por uma. O bit de
  cada arma é a posição dela na lista da loja do jogo; os outros itens da loja
  ficam como estão. O botão LIBERAR ARMAS NA LOJA continua igual.
- **Verde no baú também no padrão:** no baú o número fica verde quando
  o item chega no padrão do jogo, como nos slots (granadas, munição, curas).
- **Arco longo só da Sheva e Metralhadora giratória só do Chris:**
  o editor não oferece essas armas no outro personagem, e arrastar, Dar e
  Para o Chris / Para a Sheva também respeitam isso.
- **Lança-granadas carregam:** os seis lança-granadas não têm tabela
  de melhorias; o pente de 12 vem da tabela de armas do jogo. Cada cartucho
  carrega o lança-granadas dele, como no jogo, e há Encher e número verde.
- **Números do baú numa faixa própria:** cada casa tem, embaixo do
  ícone, uma faixa escura com o número, que nunca cobre o item (nem com 32.767),
  com as cores dos slots: branco, verde no limite e o ∞ verde. Os 54 espaços
  e os 50 tesouros continuam cabendo sem rolagem.
- **Juntar munição:** soltar munição em cima da mesma munição junta
  até o limite também no mesmo personagem e no baú (antes trocava de lugar).
- **Armas da DLC com pente cheio:** a Px4 e as duas Samurai Edge (do
  Wesker e do Barry) entram com o pente cheio (25, 15 e 30), têm Encher, ficam
  com o número verde no limite e recebem a munição de pistola.
- **Seta das melhorias do jogo:** na tela de melhorias, a seta
  dourada da tela Organize sobe, com a animação do jogo, na linha sob o mouse
  enquanto ela ainda pode subir e no slot da arma.

### Correções depois do lançamento
As correções entram na própria 1.1.0 (o download da release é atualizado).

- **03/12 — Slots no tamanho do jogo:** na aba Personagens, os slots do
  Chris e da Sheva ficam do tamanho do inventário do jogo em 720p, com os
  ícones de 64 px na mesma posição e com a mesma nitidez do console. O quadro
  da arma equipada e o brilho do slot escolhido ficam encaixados na borda de
  cada casa. Sai a placa com o nome do item embaixo dos slots.
- **03/12 — Baú sem moldura:** na aba Inventário saem a moldura ARCHIVE e o
  fundo escuro; ficam só as casas, com o cursor roxo.
- **03/12 — Combinar como o jogo:** arrastar uma erva verde em cima de outra
  verde (ou uma vermelha em cima de uma verde) no mesmo personagem combina as
  duas, como no jogo; antes o editor tentava juntar e não fazia nada. Itens
  iguais só se juntam ao combinar quando o jogo deixa: granadas, ovos e
  munição.
- **03/12 — Arco longo e Gatling com quantidade fixa:** como os coletes e o
  bastão de choque, o editor grava 1 (a quantidade com que o jogo dá essas
  armas) e não deixa mudar; a tela continua mostrando ∞.
- **03/12 — Janela fixa:** a janela abre sempre em 1280 x 880, sem
  redimensionar nem maximizar.

---

## 1.0.0 — 2026-10-19

Primeira versão.

### Correções depois do lançamento
As correções entram na própria 1.0.0 (o download da release é atualizado).

- **19/11 — Abas Figuras e História:** saem da barra de abas. Os
  desbloqueios delas continuam na aba Desbloqueios (Figuras, Figuras extras
  e os 12 arquivos da Biblioteca), e o jogo mostra tudo como antes. As
  telas continuam no código, só não aparecem.
- **19/11 — Desbloqueios sem rolagem:** cada lista escolhe o número de
  colunas e, se precisar, diminui a altura das linhas para caber inteira.
  As 46 Figuras e as 19 armas da munição infinita aparecem de uma vez, sem
  barra de rolagem, no tamanho normal da janela.
- **19/11 — Ícone:** o 5 de fogo da tela de título agora vem com o fogo em
  volta, recortado com a máscara que o próprio jogo usa nessa textura.
- **19/11 — Ícone e nome no .exe:** o .exe do Windows publicado desde 18/11
  saía sem o ícone e sem o nome do programa nas propriedades do arquivo;
  volta a ter os dois.
- **19/11 — Fundo da aba Save:** sai a arte grande do Chris. À esquerda
  entram, deitados, o Chris (crachás e pistola) e a Sheva (crachá e colar)
  da mesa do menu do jogo e, nos cantos vazios, redes orgânicas dos efeitos
  do jogo, junto com as células e veias da tela de título. Nada passa por
  cima dos textos, da linha das abas nem do banner.
- **19/11 — Células e veias nítidas:** as células e veias do fundo da aba Save
  também ganham cópias já redimensionadas com filtro e não ficam mais
  serrilhadas.
- **18/11 — Imagens nítidas:** os ícones, as ilustrações das armas, as
  imagens da Biblioteca, os retratos e as figuras do Chris e da Sheva e o
  fundo de pedra não ficam mais serrilhados nem em blocos. A interface
  reduzia e ampliava as imagens repetindo ou pulando pixels; agora cada uma
  tem cópias já redimensionadas com filtro, a partir da mesma arte do jogo,
  nos tamanhos em que aparece, também com a escala do sistema em 125% e 150%.
  O executável ficou cerca de 8 MB maior.
- **18/11 — Fonte do jogo nos textos:** os textos das abas voltam à
  máquina de escrever do jogo, agora tirada da versão de PC, num tamanho
  normal e com a sombra escura que o jogo põe nas letras. A Noto Sans Mono
  fica só como reserva para os poucos caracteres que o jogo não tem.
  Títulos, botões e a tela inicial não mudaram.
- **18/11 — Ilustração das armas:** no painel do slot, a ilustração da
  Biblioteca fica à esquerda do nome, sem o retângulo preto, e sobra mais
  altura para a lista de escolha.
- **18/11 — Samurai Edge do Barry:** a 0x0112, arma do Barry no The
  Mercenaries Reunion, entra no baú e nos slots do Chris e da Sheva, com o
  ícone dela (a pistola preta com o emblema dos S.T.A.R.S.). Testada no
  jogo da Steam: atira, recarrega e continua no save depois que o jogo
  grava. Na campanha ela fica no slot sem figura, porque o ícone está numa
  textura que só o Mercenaries Reunion e as DLCs carregam.
- **18/11 — Samurai Edge do Wesker:** passa a mostrar o ícone que o jogo usa
  para ela (a pistola com lanterna) no lugar da silhueta da loja.
- **18/11 — Ficha das pistolas:** a Px4 e as duas Samurai Edge mostram no
  painel a ficha lida no jogo: potência, capacidade, recarga, crítico,
  perfuração e mira. O crítico da Px4 (×7) dá 87,5% de chance num tiro na
  cabeça de um Majini; as outras duas, 12,5%. O painel avisa também que as
  três vendem por ₦0.
- **18/11 — Abas Itens Extras e Inimigos:** saíram. Eram só de consulta e
  não mudavam nada no save; o editor fica com as abas que editam o save e a
  História. O executável ficou cerca de 0,5 MB menor.
- **13/11 — Nomes e moldura:** os nomes com o inglês não têm mais
  parênteses dentro de parênteses: "Ovo podre (Egg, Rotten)", "Erva V+Vm
  (Herb, G+R)". Nos quadrados do baú, dos tesouros, da escolha do item e dos
  itens extras aparece só o nome em português, sem reticências; o nome
  completo fica nos slots dos personagens e no painel do item. O spray usa o
  nome do jogo, First aid spray. Nos slots dos personagens, a linha de cima
  (slot, quantidade, "alterado" e classe) não passa mais da borda do cartão.
  A moldura do item escolhido fica na borda do quadrado, com os cantos retos
  e sem brilho por cima do número, da quantidade e do ícone.
- **13/11 — Fonte dos textos:** os textos das abas passam a usar a Noto Sans
  Mono em negrito, bem mais legível que a máquina de escrever do jogo em
  letra pequena, e ficaram um pouco menores para a tela não ficar carregada.
  Títulos e botões continuam na serifada do jogo, e a tela inicial (antes de
  abrir um save) não mudou.
- **11/11 — Leitura das telas:** os nomes dos itens não são mais cortados:
  até três linhas no baú e na escolha do item, e até duas nos slots dos
  personagens (a quantidade passou para a linha do número do slot). No baú,
  a quantidade tem um fundo escuro para ser lida sobre ícones claros; os textos de apoio ficaram mais claros; e uma
  arma descarregada, como o lança-granadas, não mostra mais "× 0". Nas
  melhorias, as estrelas (Crítico, Perfuração, Alcance) ficaram maiores e o
  nível aparece em número à direita.
- **11/11 — Licenças:** o programa passa a vir com o arquivo
  `AVISOS-DE-TERCEIROS.txt`, com a lista das bibliotecas de código aberto
  usadas e os textos de licença delas; a janela Sobre cita o arquivo. A
  licença de uso do programa (freeware) aponta para ele.
- **11/11 — Restaurar backup:** no menu Arquivo, "Restaurar backup…" abre
  a pasta das cópias do save aberto; a escolhida toma o lugar do save, depois
  de uma confirmação. O save que estava lá também é guardado antes, e um
  arquivo que não é save do jogo é recusado. Os backups antigos servem.
- **11/11 — Arquivo alterado por fora:** se outro programa (ou o jogo)
  gravar no save depois que ele foi aberto no editor, salvar não escreve
  mais por cima sem avisar: o editor pergunta antes. Confirmando, grava o
  que está na tela e guarda nos backups o arquivo como estava no disco.
- **11/11 — Backups:** cada perfil do Xbox e cada conta do PC tem agora a
  sua pasta dentro de `backups/`, com a data e a hora no nome do arquivo, e
  ficam as 10 cópias mais novas de cada save (eram 20, sem separar por
  dono). Os backups feitos antes continuam onde estão e nunca são apagados.
- **11/11 — Abrir:** um arquivo com mais de 4 MB é recusado em vez de ser
  lido inteiro para a memória. Sem save do RE5 na Steam, o diálogo de abrir
  começa na pasta do save do Xbox em Documentos, ou na pasta pessoal.
- **11/11 — Keyvault:** um `console/kv.bin` cujo certificado não é o da
  chave é recusado ("keyvault inválido") em vez de assinar um save que o
  console não aceitaria.
- **10/11 — Arma equipada:** no painel de um slot do Chris ou da Sheva, o
  botão EQUIPAR põe a marca E na arma (a arma com que o personagem começa o
  capítulo), e o cartão do slot mostra o E. Testado no jogo da Steam.
- **10/11 — Loja do jogo:** na aba Desbloqueios, o botão LIBERAR ARMAS NA LOJA
  põe as 18 armas à venda. Só liga os bits das armas e preserva os outros.
- **10/11 — Backups:** ficam os 20 mais recentes de cada save; duas gravações
  no mesmo segundo não apagam mais o backup anterior.
- **10/11 — Correções:** a aba Figuras volta às Figuras ao abrir um save de
  Xbox com as extras na tela; um nome de arquivo antigo (Latin-1, no Linux)
  não fecha mais o programa; um pacote do Xbox corrompido dá erro em vez de
  usar memória sem limite; o arquivo 1 da Biblioteca tem o mesmo nome nas
  abas Desbloqueios e História.
- **10/11 — Removido:** a ferramenta `extrair-kv` saiu do projeto. O `kv.bin`
  continua opcional, na pasta `console/`.
- **04/11 — Windows:** o `.exe` fechava ao abrir no Windows, por causa de uma proteção da compilação (Control Flow Guard). Sem ela, abre normalmente. Testado no Windows 10.
- **03/11 — Baú com o tamanho certo (Xbox 360 e PC):** o baú do jogo tem 54
  itens e 50 tesouros, mas o editor mostrava 84 espaços no Xbox e 74 no PC como
  se fossem todos iguais. Os tesouros apareciam pela metade e os últimos
  espaços eram dados da partida, como a dificuldade e a fase. Agora o editor
  separa os 54 itens dos 50 tesouros, com uma aba própria e o botão "Colocar
  todos", e não grava mais nos dados da partida. A aba Inventário não oferece
  mais tesouro como item.
- **04/11 — Melhorias das armas:** nos slots e no inventário, o botão Melhorar
  mostra Potência, Recarregamento, Capacidade e as estrelas de cada arma, só até
  o limite dela. Trocar ou esvaziar um item agora zera os níveis, para a arma
  nova não herdar os da anterior.
- **04/11 — Escolhas e rolagem:** as listas suspensas que cobriam os itens
  viraram botões sempre à vista; a barra de rolagem ficou fina, com a cor do
  jogo e numa faixa própria, em todas as abas; o painel de edição ficou mais
  largo e mostra mais itens. O filtro do baú não oferece mais Tesouro, Chave e
  Arquivo.
- **03/11 — Quantidade máxima de 32.767:** no baú e nos slots do Chris e da
  Sheva. Testado no jogo da Steam: acima disso, as quantidades aparecem
  negativas ou erradas. A aba Inventário agora avisa que quantidades altas
  voltam ao padrão do jogo ao mover o item para os slots dos personagens.
- **29/10 — Abas novas e visual:** aba **Figuras** com a máquina de cápsulas
  e as bolinhas do jogo (46 + 10 extras no PC); aba **Inimigos** com as fotos
  e os nomes da tela de Recordes (inimigos, animais e personagens); a aba Save
  ganhou Chris e Sheva da arte do The Mercenaries, células e veias da tela de
  título ao fundo, e a faixa e os painéis ficaram translúcidos; a linha de
  baixo da barra de abas ficou mais marcada; Itens extras sem o grupo das
  armas de inimigos; a aba História sem a imagem do arquivo "A História de
  RESIDENT EVIL"; ícone novo: o 5 de fogo da tela de título, sem fundo.
- **28/10 — Figuras:** a lista ganhou a Nº 46, Wesker (raro), e o save de PC
  ganhou a lista das 10 Figuras extras (menu Extra Figures), conferidas no
  jogo da Steam.
- **26/10 — Aba Save:** o logo do jogo em alta resolução, tirado da tela de
  título, no lugar da miniatura pequena do save.
- **24/10 — Arte da aba Save:** a faixa do topo mostra a Sheva do
  The Mercenaries com a faca, no lugar da Sheva de capuz vermelho.
- **22/10 — Save corrompido no Xbox 360 depois de ativar a munição infinita
  no jogo:** ao ligar o modo, o jogo grava um valor numa área que o editor
  deixava fora do checksum, e o save editado aparecia como corrompido. No
  Xbox o checksum agora inclui essa área; o save de PC continua com a regra
  dele. README e LEIA-ME explicam, com prints do jogo, como ativar a munição
  infinita antes de começar a campanha.
- **21/10 — Uso de memória:** as abas Personagens e Itens extras abriam de
  novo o atlas de ícones (8 MB) em cada ladrilho, e a memória chegava a
  189 MiB. Agora cada imagem é aberta uma vez só e o editor fica entre 70 e
  80 MiB em todas as abas.

### Saves
- **Xbox 360 e PC (Steam)**, com detecção automática da plataforma. No Xbox,
  só abre saves do Resident Evil 5 (Title ID `434307D4`) em pacotes CON.
- **Gold / Money, Exchange Points e data do save.**
- **Desbloqueios:** roupas do Chris e da Sheva, filtros de tela, munição
  infinita das 19 armas (com o ícone de cada uma), os 12 arquivos da
  Biblioteca e as 46 Figuras. Só os bits de cada lista são alterados.
- **Personagens:** os 9 slots do Chris e da Sheva, oferecendo só o que o jogo
  aceita em cada slot.
- **Inventário (baú):** 54 itens e 50 tesouros, em grade de ícones como
  no jogo, com filtro por categoria.
- **Só no Xbox:** perfil (XUID) com a gamertag, Device ID ("Copiar de outro
  save…") e nome do save no dashboard (RENOMEAR, com DESFAZER).
- **Só no PC:** Steam ID. O diálogo de abrir já começa na pasta da Steam, no
  Windows e no Linux (nativo, Flatpak e Snap).

### Assinatura do Xbox 360
- O save sai sempre assinado e pronto para o console. Ordem das chaves:
  1. `console/kv.bin` ao lado do programa (o keyvault do seu console);
  2. o kv.bin embutido numa compilação pessoal GOLD (`--features kv-embutido`);
  3. a chave interna do programa, sempre disponível.
- Checksum do jogo, hashes SHA-1 do pacote e assinatura recalculados e
  conferidos a cada gravação.

### Consulta
- **Catálogo dos 407 registros de item**, com nome oficial, ID, descrição do
  jogo, marca de DLC e os 174 ícones originais do RE5 e das DLCs.
- **Ficha das armas e granadas** com a ilustração da Biblioteca do jogo (30
  ilustrações).
- **Itens Extras:** objetos de fase, itens das DLCs, não testados e internos,
  só para consulta.
- **História:** os 12 arquivos da Biblioteca com as ilustrações do jogo, os 26
  documentos das fases e os 9 das DLCs, traduzidos para o português.

### Visual
- Tudo vem dos arquivos do *BIOHAZARD 5* e das DLCs, em PNG sem perda: tela
  de título, título com o BIOHAZARD e o 5 de fogo, faixa e abas dos menus,
  listas no estilo da Biblioteca, retratos do Versus, figuras do Chris e da
  Sheva, caixa de itens e a pedra da tela de Recordes.
- Fontes do jogo embutidas (máquina de escrever e serifada), com os acentos do
  português montados com peças da própria fonte.
- Interface nativa em Slint, sem navegador nem WebView.

### Segurança
- **Gravação segura:** grava numa cópia, lê de volta e confere; só então troca
  pelo original. Backup automático na pasta `backups/` antes de cada gravação.
- Itens que travam o jogo (chaves das fases) não são oferecidos; conteúdo de
  DLC é só para consulta.
- O perfil do Xbox é apenas lido; o editor guarda somente "XUID → gamertag".
- Nenhum `unsafe` no código do editor, checagem de estouro de inteiros e RELRO
  completo no Linux.

### Validação
- 58 testes automáticos no editor e 68 no `extrair-kv`.
- **No console:** saves editados e reassinados com a chave interna carregam
  normalmente no Xbox 360, com os itens no jogo.
- **No PC:** num save real da Steam, os valores editados aparecem no jogo, e
  gravar sem alterações devolve o arquivo idêntico byte a byte.
