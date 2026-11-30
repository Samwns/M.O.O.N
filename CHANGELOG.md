# Changelog — M.O.O.N

Mudanças relevantes de cada versão. Formato inspirado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/).

## [0.5.0] - 2026-11-30

### Alterado
- **Compilado com o OFS 3.0:** o APK sai do compilador, do runtime e da stdlib da 3.0 (`ofs/dist` do repositório do OFS, o mesmo commit). Do lado do Android, as declarações do sistema (`ALooper`, `AChoreographer`, `AAudio`, `__android_log_write`, `memcpy`/`strdup` etc.) vêm dos cabeçalhos do NDK pelo xenolith, em vez de escritas à mão; o código gerado faz o mesmo.
- **Fontes no padrão `;`** da 3.0 (fim de instrução com `;`).
- **`build.sh`:** usa o `ofscc` do próprio repositório do OFS (`ofs/dist`) em vez de compilar o compilador com o `ofs` instalado no sistema (que pode ser de outra versão); `MOON_OFSCC_FONTE=1` volta ao modo antigo. O build de desktop também usa o launcher do repositório.

### Corrigido (no OFS 3.0, com efeito no app)
- `process.args()` perdia o último argumento no kernel do moto g(8) (o `/proc/self/cmdline` dele não termina em `\0`).
- `ofs_array_pop` de um campo (`ofs_array_pop(p.itens)`) devolvia o endereço em vez do valor.

## [0.4.1] - 2026-11-28

### Alterado
- **Desenho mais leve:** o app passa a usar o OFS com canvas de 4 bytes por pixel já na ordem da janela (antes 8, convertidos a cada quadro). A cópia para a tela vira uma cópia de memória por linha. Medido no moto g(8) power: 4 a 8% menos CPU rolando a interface, telas idênticas pixel a pixel. O player (`player.ofs`) e o `moon_icon` escrevem no formato novo.
- **Compilador do OFS mais novo:** variáveis dos laços em registrador (sem `stacksave` por volta), sem a barreira que impedia a vetorização no Android, e as correções dos bugs levantados pelo M.O.O.N (lista literal sem tipo em texto, chamada a função inexistente, `const` com expressão, `>>` em `u64`).

### Corrigido
- **APK do CI com o OFS antigo:** o workflow pegava o compilador do `.deb` da última release do OFS (2.0.3), mais antigo que a stdlib da `main`. Agora ofscc, runtime e stdlib vêm todos do checkout da `main` do OFS.

## [0.4.0] - 2026-11-27

### Adicionado
- **Importar pelo .exe ou pela pasta, de qualquer lugar:** o botão + abre o gerenciador de arquivos (na última pasta usada); tocar no .exe do jogo importa a pasta dele, ou "Importar esta pasta" dentro dela. Nada de pasta fixa: a Download deixou de ser varrida automaticamente. **Pasta de jogos** opcional: escolhida pelo usuário, lista os jogos dela na tela de importar. No gerenciador, voltar sobe uma pasta.
- **Boas-vindas e tutorial:** tela de boas-vindas na primeira abertura (com o pedido de acesso aos arquivos) e a tela "Como importar jogos" (copiar o jogo, escolher o .exe/pasta, plugins, patches, pasta de jogos), também no menu ⋮ da Biblioteca, na tela de importar e nas Configurações.
- **Importação compacta do MOON. (opcional, desligada por padrão):** ligada, o jogo fica inteiro dentro do app (1,3 GB, contra 2,1 GB da pasta original), e a pasta original pode ser apagada depois. O áudio é copiado sem perda, mas só do `ps1`: o `ps0` é uma cópia exata das músicas dele (conferido por SHA-256). Dos vídeos, é copiado um por nome, o que o player usa. Sem ~1,7 GB livres, áudio e vídeo continuam sendo lidos da pasta original. Desligada (padrão), só scripts e imagens são convertidos (~1 min) e o resto é lido da pasta do jogo.
- **Vídeos Xvid/DivX (MPEG-4 Part 2 ASP):** decodificador novo em OFS (`mpeg4v.ofs` na stdlib), saída bit a bit igual à do FFmpeg nos 4 vídeos do jogo e do patch (menos o último quadro do `op` do patch, que o FFmpeg tira do buffer no fim). Toca os vídeos traduzidos do patch PT-BR e os `op.avi`/`start.avi` originais. Entre as versões de um vídeo, o player prefere a que tem áudio PCM.
- **Patches que vêm como pacote do jogo** (ex.: patch PT-BR da Kikachan Games): "Importar patch" aceita o instalador `.exe` (Inno Setup, extraído em OFS sem executar nada, com LZMA/LZMA2 próprio) ou a pasta com `MOON_PT-BR` + `.lst`. O pacote vira um patch com scripts próprios. Os acentos, que no patch são símbolos ASCII desenhados pela fonte Kika-Gothic, viram UTF-8, e só as imagens editadas são convertidas. Trocar de patch recomeça na tela de título, e o save grava o patch em uso. Os vídeos traduzidos também são extraídos e tocam com o patch ativo. Religar o patch volta ao último usado.
- **Plugins publicados por todas as versões:** URL padrão dos plugins = `releases/latest/download/index.json` do GitHub (campo editável + "Restaurar padrão", 404 explicado), campos de texto (URL, renomear, descrição, busca) com o teclado do sistema (cursor, colar, Gboard), e o workflow `build-packs.yml` gera em matriz html5 (rpgm, tyrano), todas as versões do Ren'Py com RAPT (`plugins/renpy/versions.txt`) e do Godot 4.x (`plugins/godot/versions.txt`, motor compilado e em cache), publicando `*.moonpack` + `index.json` na última release ou na tag informada.
- **Modo de controle (novel/gamepad):** ao tocar em Jogar/Continuar aparece uma escolha, com **novel** como padrão: **Novel** (botões laterais/flutuantes + botão **⋮** no canto, sem D-pad nem losango) ou **Gamepad** (D-pad + losango + **⋮**; as colunas laterais saem), com "lembrar para este jogo". A escolha é salva por jogo e pode ser trocada ao segurar o card, nos Detalhes e dentro do jogo. Menu ⋮: Salvar, Carregar, Auto, Pular, Histórico, Esconder interface, Orientação, Trocar modo, Configurações, Sair (em paisagem, em 2 páginas).
- **Navegação redesenhada:** botão **+** para adicionar jogo, ícone da lua e menu **⋮** na barra superior, abas embaixo (Biblioteca, Saves, Plugins, Configurações; voltar na aba volta à Biblioteca, na Biblioteca sai do app) e **segurar** card/linha para abrir as ações (jogo: Jogar, Detalhes, Renomear, Trocar capa, Apagar da biblioteca com confirmação, sem apagar os arquivos; saves e plugins também); botões do player em paisagem não cobrem mais o D-pad.
- **Gamepad na tela com estilos de botões:** D-pad + 4 botões em losango (Teclado, Xbox, PlayStation com ✕ ○ □ △ ou confirmar com ○, Nintendo), botão de confirmar/cancelar configurável por estilo, mostrar/ocultar, e suporte a controle físico/teclado (A/B/X/Y, setas, START/SELECT, Enter/Espaço/Esc) com ocultar automático.
- **Motores dentro do app, sem instalar APK:** Ren'Py (8.3.7, 8.4.1) e Godot (4.7.2) rodam dentro do próprio M.O.O.N, carregados de pacotes `.moonpack`.
- **Pacotes de motor por versão exata** (`renpy-8.4.1`, `godot-4.7.2`…), instalados lado a lado. Podem ser importados de `Download/` ou baixados de um repositório (`index.json`).
- **RPG Maker MV/MZ e TyranoBuilder** (base): rodam numa WebView, com shims de save.
- **Gerenciador de saves:** pasta `/sdcard/MOON/saves/<motor>/<jogo>/` e aba Saves com exportar, importar, backup e apagar.
- **Capa, ícone e nome automáticos** para jogos Ren'Py e Godot.
- **Tela de detalhes:** descrição editável e screenshots tiradas do próprio jogo.
- **Patches de tradução** (motores que suportam, hoje o MOON.): importar, ativar/desativar, remover e exportar o modelo.
- **Temas:** preto e branco (padrão), mais 5 prontos e um personalizado com seletor de cor para cada cor da interface.
- Segurar o botão voltar dentro de um jogo abre a opção de voltar à biblioteca.

### Corrigido
- **App travando (~2–9 quadros/s nas listas):** limpar a tela levava ~55 ms por quadro (o `canvas.fill_rect` do OFS chamava uma função por pixel); retângulos arredondados, texto, ícones e imagens misturavam pixel a pixel. Agora: preenchimento por linha (`memcpy`), só as faixas dos cantos passam pelo rasterizador, máscara alfa recortada uma vez (`canvas.blend_mask`) e imagens copiadas direto. O build Android também passa o IR por `ir_hoist.awk` (variáveis dos loops em registrador, sem `stacksave`/barreira por volta). Medido com simpleperf no Moto G8 Power.
- **Qualidade da interface (Configurações > Personalização > Desempenho):** Nítida (100%), **Equilibrada (75%, padrão)** ou Rápida (60%): o app desenha num buffer menor e o Android amplia (`oal.render_scale`). Equilibrada: rolagem de ~12 para ~20–30 quadros/s, com o texto um pouco mais suave.
- **Vídeos com cortes:** o relógio do vídeo seguia a posição do áudio, que só anda a cada bloco entregue pela thread de áudio; o vídeo repetia e pulava quadros (1.209 pulados em 3.327 no `op`). Agora o relógio é o do vsync, puxado devagar para o áudio (26 pulados). O vídeo desenha a 50% (ele é 640×480, sem perda) e o próximo quadro é decodificado no quadro de tela ocioso: nenhum quadro passa de ~36 ms.
- **MOON. DVD Edition:** a importação aceita o pacote `MOON`/`MOON.lst` (o nome acompanha o `MOON.EXE`), além de `moon_eng`.
- **Patch PT-BR não aparecia no MOON.:** com o idioma do texto em japonês (`game_lang: ja`) o player lia os scripts JP e ignorava o patch (escrito para o texto EN); agora um patch ativo força o texto EN ao jogar e ao ativar/instalar o patch.

### Alterado
- **Ícones dos motores:** Ren'Py virou uma cobra (Python) e Godot ganhou a cabeça de robô do logo, no lugar do ícone genérico de plugin.
- **Releases automáticas:** push na `main` que mexe no app gera o APK e cria/atualiza a release `v<versão do app.oal>` (levando o `index.json` dos plugins da release anterior); push que mexe em `plugins/` refaz só os pacotes afetados e publica na última release. As publicações não se atropelam (concorrência serializada).
- Tela de detalhes: Jogar/Continuar/Carregar logo abaixo das informações do jogo.
- **Um menu só no player:** o botão ☰ saiu; o ⋮ concentra tudo (inclusive patch e texto em japonês), e o botão voltar e o START abrem esse mesmo menu. Em paisagem, o menu tem 3 páginas, com "Voltar" em cima e "Mais" embaixo.
- **Patch genérico:** saiu o botão "Instalar patch PT-BR incluso". O APK não traz mais nenhum patch, e os textos falam de "patch de tradução", sem nomear PT-BR.
- Saves do MOON. migrados para `/sdcard/MOON/saves/moon/<jogo>/`, sem perda.
- O botão voltar das barras passou para o lado esquerdo.

## [0.2.0]

### Adicionado
- **Player do MOON.** (Tactics, 1997) 100% em Obsidian Fault Script:
  - jogo em paisagem e tela cheia, com a interface sobreposta (caixa de texto, botões flutuantes, D-pad);
  - auto, pular, histórico e escolhas;
  - 12 slots + salvo rápido com miniatura;
  - galeria com CGs desbloqueadas;
  - mapas com marcador e placa de horário;
  - patch PT-BR;
  - áudio original.
- **Importação no celular** com detecção de motor (MOON., Ren'Py, Unity, Windows) e conversão com barra de progresso.
- **Biblioteca** com capas, busca e selo de motor; gerenciador de arquivos; configurações em abas (idioma, controles, opacidade, orientação, volumes).
- Ícones vetoriais em todos os botões, inclusive os ícones de cada motor.

## [0.1.0]

### Adicionado
- Primeiro APK do M.O.O.N: app Android nativo escrito em OFS, com a interface na sub-linguagem OAL, sem Java nem C próprios.
