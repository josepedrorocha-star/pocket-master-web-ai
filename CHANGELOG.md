# Novidades / Changelog

## v1.5.10 — 03-12-2026 — texto do controlador MIDI corrigido

- **Controlador MIDI › secção 2**: o texto dizia que a app tinha de estar aberta enquanto tocas, o que já não é verdade desde o botão **"Enviar para o Chocolate"** (v1.5.5). Agora explica as duas maneiras: com a app aberta (qualquer controlador MIDI) ou sem computador, gravando a configuração no Chocolate. Corrigido em português e em inglês.

## v1.5.9 — 03-12-2026 — revisão geral e proteção dos dados

- **Presets mais seguros** (versão de desenvolvimento V98): se o navegador ficar sem espaço, a app avisa em vez de deixar de gravar em silêncio. Se os presets guardados estiverem estragados, a app guarda uma cópia à parte antes de abrir os de exemplo (antes eram substituídos).
- **Biblioteca de IRs** passa para o armazenamento grande do navegador (IndexedDB), libertando espaço para os presets. A mudança é automática na primeira vez que abres a app.
- **Enviar para o Chocolate**: se cancelares, nada fica alterado e a app diz "Cancelado"; se o Chocolate já tiver aquela configuração, diz isso em vez de "Enviado".
- **Inglês**: traduzidos o texto da ligação do controlador e cinco avisos que ainda apareciam em português.
- **Telemóvel**: botões pequenos do editor (ligar/desligar bloco, mover) mais fáceis de tocar; campos com nome para leitores de ecrã.
- **Ícone** próprio para Android (não fica cortado quando instalada).
- Limpeza de código antigo que já não era usado.

## v1.5.8 — 03-12-2026 — Chocolate por Bluetooth

- **Novidade** (versão de desenvolvimento V97): na área Controlador MIDI › secção 1, botão **"Ligar por Bluetooth"**. O controlador (por exemplo o M-VAVE Chocolate Plus) liga-se à app sem fios, por BLE-MIDI, e a ponte (secção 2) funciona como por USB: «Aprender», ações nos botões e afinador da app. Funciona no Chrome/Edge do Windows, Mac e Android, também num telemóvel ou tablet ligado à pedaleira.
- Para configurar a memória do Chocolate (secção 3) continua a ser preciso o cabo USB.

## v1.5.7 — 03-12-2026 — afinador do controlador também na app

- **Novidade** (versão de desenvolvimento V96): com o controlador ligado ao computador, quando ligas o afinador com o pé a app abre também a página **Afinador** e liga o afinador da app. Quando o desligas, desliga-o e volta à página onde estavas. Pode desligar-se na área Controlador MIDI › secção 2 («Ao ligar o afinador pelo controlador, abrir também o afinador da app»).
- O afinador da pedaleira acompanha o botão do controlador: se o botão alterna (como o Chocolate, 127/0), a app segue o valor e não se desencontra.

## v1.5.6 — 03-12-2026 — gravação no Chocolate mais segura

- **Correção** (versão de desenvolvimento V95): ao gravar no Chocolate, a app grava só o que mudou, em blocos pequenos, como faz o CubeSuite. Antes gravava a zona Avançada inteira (cerca de 13 000 bytes) e, no Windows, podia falhar com "O Chocolate não respondeu".
- Se o Chocolate não responder, a app espera um pouco e tenta outra vez (até 3 vezes). Se mesmo assim falhar, a mensagem diz em que endereço parou.

## v1.5.5 — 03-12-2026 — enviar a configuração para o Chocolate

- **Secção 2 (configuração fácil)**: novo botão **"Enviar para o Chocolate"**. Escolhe o que fazem os botões A–D e a app grava isso na memória do Chocolate, para ele funcionar ligado à pedaleira, sem o computador. Se o Chocolate ainda não foi lido, a app lê-o primeiro.
- **Secção 3 (configuração manual)**: edita as mensagens à mão e carrega em "Gravar no Chocolate".
- **Correções conforme o manual da Pocket Master (firmware 1.3.0)**: preset anterior/seguinte = CC 24/25, banco anterior/seguinte = CC 22/23, ir para um preset = CC 1 (1–100), em vez de Program Change. Novas ações "Banco anterior/seguinte". "Preparar para a Pocket Master" passa a pôr A = preset anterior, B = preset seguinte, C = afinador, D = looper. O editor mostra os nomes dos CC 1, 6, 22–25, 65–67, 94 e 95.
- As ações que só funcionam com a app aberta dizem "(só com a app)".

## v1.5.3 — 02-12-2026 — ligação USB mais segura

- **Correção**: quando a pedaleira aparece com mais do que uma porta USB-MIDI (no Windows, por exemplo "Pocket Master" e "MIDIIN2 (Pocket Master)"), a app experimenta cada uma e fica com a que responde. Antes podia ficar com a porta errada e a pedaleira nunca respondia ("Nomes lidos: 0", "resposta inválida").
- O registo mostra sempre a porta usada e, se a pedaleira não responder, lista as portas MIDI encontradas e dá dicas do que experimentar.

## v1.5.2 — 02-12-2026 — preset anterior/seguinte pelo controlador

- **Correção**: os botões "Preset anterior / seguinte" e "Ir para o preset" do controlador eram ignorados sem aviso quando a pedaleira estava ocupada (por exemplo a ler os presets logo depois de ligar). Agora esperam até 5 s que a pedaleira fique livre, mudam de preset e a app mostra "Pedaleira no preset Pxx · nome". Se continuar ocupada, aparece um aviso.

## v1.5.1 — 02-12-2026 — correção na ponte do controlador

- **Correção**: quando dois botões do controlador enviam o mesmo CC com valores diferentes (por exemplo A = valor 0 e B = valor 127), a app passa a distingui-los pelo valor. Antes, carregar em A fazia também a ação de B (e as duas anulavam-se).
- Ao «Aprender», a app avisa se a mensagem já pertence a outro botão e marca as duas linhas como «repetido». Se um toque ativar vários botões ao mesmo tempo, aparece um aviso.
- Nova opção «só com o valor N» em cada botão e «Última mensagem» com os bytes recebidos, para ajudar a diagnosticar.

## v1.5.0 — 02-12-2026 — controlador MIDI e configurador do Chocolate Plus

- **Nova área "Controlador MIDI"** (versão de desenvolvimento V89), no menu lateral.
- **Ponte**: liga um controlador de pé por USB (por exemplo o M-VAVE Chocolate) e escolhe o que cada botão faz na pedaleira: preset anterior/seguinte, ir para um preset, setlist, ligar/desligar um bloco (NR…RVB), afinador, looper, bateria, volume do preset, modo palco ou um CC à escolha. Carrega em "Aprender" e pisa o botão; a app percebe sozinha se o botão é momentâneo ou não. Opções: ligar sozinho quando a app abre e "MIDI thru" (passar à pedaleira as mensagens sem ação). Funciona com qualquer controlador MIDI.
- **Configurador do Chocolate Plus**: lê e grava a memória do próprio Chocolate Plus por USB, como a app CubeSuite: modo de funcionamento, canal MIDI, modo personalizado (um CC por botão) e modo avançado (8 grupos, tipo de botão e listas de mensagens PC/CC/Notas). "Funções rápidas" para a Pocket Master (ligar/desligar blocos, afinador, looper, bateria) e dois arranques rápidos: "Preparar para a Pocket Master" e "Preparar para a ponte da app".
- **Segurança**: cópia de segurança automática na primeira leitura (no navegador) e em ficheiro `.fcp`; cada gravação é confirmada pelo Chocolate, relida e comparada; no fim a app lê tudo outra vez. "Repor a cópia" devolve o Chocolate ao estado guardado.
- Protocolo adaptado do projeto aberto [Chocolate Studio](https://github.com/matheus3301/chocolate-studio) (licença MIT, © 2026 Matheus Monteiro).

## v1.4.0 — 02-12-2026 — ajuda e diagnóstico

- **Monitor MIDI** (versão de desenvolvimento V88): menu ⋮ › Ajuda › Monitor MIDI, ou na área Pedaleira. Mostra as mensagens enviadas (→) e recebidas (←) da pedaleira, por USB ou Bluetooth, com hora, tipo (SysEx, CC, Program Change…), o nome do comando quando a app o sabe e os bytes. Dá para pausar, limpar, filtrar, juntar as repetidas e copiar.
- **Ajuda com a ligação**: quando a ligação à pedaleira falha, abre-se sozinha uma ajuda passo a passo (navegador, cabo e porta USB, fechar outras apps, permissão MIDI, voltar a ligar, Bluetooth), com o passo mais provável destacado, um diagnóstico (navegador, Web MIDI, Bluetooth, portas MIDI encontradas) e os botões para tentar outra vez.
- **Relatar um problema**: escreve o que aconteceu e a app junta a versão, o navegador, o estado da ligação, os erros recentes, o registo técnico e as últimas mensagens MIDI. Copia o relatório ou abre logo um pedido no GitHub. O relatório não inclui as chaves API nem os presets.

## v1.3.0 — 02-12-2026 — novo afinador, para guitarra e baixo

- **Afinador novo** (versão de desenvolvimento V87), com o mesmo motor do afinador do Fretprint: mostrador com agulha, estroboscópio, nota em grande (Dó, Ré, Mi… ou C, D, E… em inglês) e a lista das cordas com o estado de cada uma.
- **Afinador para baixo**: 4, 5 e 6 cordas (Standard, meio-tom abaixo, um tom abaixo, Drop D, Drop C, Si grave e Dó agudo). Lê notas até ao Si grave (31 Hz) e corrige sozinho quando ouve a oitava de cima de uma corda, o que é frequente no baixo.
- **Guitarra**: 10 afinações (Standard, meio-tom e um tom abaixo, Drop D, Drop C♯, Drop C, DADGAD, Open G, Open D, Open E).
- **Dois modos**: Automático (descobre a corda que tocas) e Corda a corda (só ouve a corda escolhida e passa sozinho para a seguinte quando ela fica afinada).
- **Lá de referência** de 415 a 466 Hz, **canal** da interface (entrada 1, entrada 2 ou mistura), medidores das duas entradas, **medição do ruído de fundo** (e do zumbido de 50 Hz), **nota de referência** para ouvir e botão **Copiar diagnóstico** para pedidos de ajuda.
- O instrumento, a afinação, o modo, o canal e o Lá ficam guardados. Na primeira vez, se o instrumento escolhido em "Criar com IA" for um baixo, o afinador abre em modo baixo.

## v1.2.2 — 12-11-2026 — pequena correção

- **Timbres de baixo em inglês** (versão de desenvolvimento V86): com a app em inglês, os timbres de baixo criados pela IA ficam com " (bass)" no nome, em vez de " (baixo)".

## v1.2.1 — 11-11-2026 — arrumação do ecrã

- **Menu lateral ajustável** (versão de desenvolvimento V85): arrasta a borda direita do menu para o alargar ou encolher (duplo clique, ou o botão "Encolher menu" no fundo, alterna entre só ícones e com texto). A largura fica guardada.
- **A app fica centrada** no espaço disponível, em ecrãs largos.
- **Caixas lado a lado com o mesmo tamanho** (Pedaleira, IRs e NAM, Gravador e looper, Criar com IA) e blocos da cadeia de sinal todos com a mesma largura, centrados.

## v1.2.0 — 11-11-2026 — timbres para baixo

- **Criar timbre com IA para baixo elétrico** (versão de desenvolvimento V84): na caixa do instrumento há agora o grupo **Baixo** (Precision, Jazz Bass, PJ, Music Man, ativo de 5/6 cordas, escala curta). A IA cria o timbre do **baixo** da música, usando os modelos próprios da pedaleira (A BassVT, Voks Bass, Bass Drive, Bass EQ), adaptado ao teu baixo.
- Os timbres de baixo ficam na categoria **Baixo** (ícone próprio na lista) e o painel de sugestões fala do teu baixo (captador da ponte, os dois ou do braço).

## v1.1.0 — 11-11-2026 — novo visual

Aspeto reorganizado ao estilo dos editores de pedaleiras modernos (corresponde à versão de desenvolvimento V83).

- **Barra lateral** com as áreas da app (Presets, Criar com IA, Pedaleira, Afinador, IRs e NAM, Bateria, Looper, Tocar com música); vê-se **uma área de cada vez** e a app lembra-se da última aberta. No telemóvel, a barra fica em cima, a deslizar para o lado.
- **Cabeçalho compacto**: estado da ligação sempre visível (USB/Bluetooth e preset ativo; carregar liga a pedaleira), Palco, PT/EN, tema e um menu **⋮** com Backup, Restaurar, Fábrica, Firmware, Exportar e Importar.
- **Editor de presets** novo: cadeia de sinal com blocos grandes e coloridos (IN → … → OUT); **carrega num bloco para o editar** e usa o botão ⏻ para o ligar/desligar; os parâmetros do bloco escolhido aparecem em grande, com setas para o bloco anterior/seguinte e a opção "Ver todos os blocos".
- Informação do timbre e "Como montar no Pocket Master" ficam em caixas que se abrem quando precisas.
- Afinador tem a sua própria página, com a nota em grande.
- Ao criar um timbre com a IA, a app abre-o logo no editor.

## v1.0.1 — 31-10-2026

- Inglês: corrigidas as palavras que ainda apareciam em português (“sugerido”, “a seguir” no Modo palco, botão “Ouvir”, ajuda dos IRs).

## v1.0.0 — 31-10-2026 — primeira versão pública

Primeira publicação no GitHub (corresponde à versão de desenvolvimento V81).

- Criar timbre com IA (banda, música e **guitarra de quem toca**); histórico de timbres.
- Editor completo com desfazer/refazer e comparação A/B; alterações em tempo real.
- Pedaleira por USB e Bluetooth: ler, gravar com nome, mudar o nome, copiar, `.prst`, volume geral e definições.
- Backup total, restaurar, repor de fábrica (com backup obrigatório) e **aviso de backup**.
- **IRs do utilizador** (User IR 1–5): enviar, ouvir e biblioteca.
- **NAM (TONE3000)**: verificar Amp + Cab e criar um timbre parecido com a IA.
- Afinador do computador e **afinador da pedaleira**.
- Bateria, looper, gravador e música no computador; **bateria e looper da própria pedaleira**.
- **Modo palco** com leitura do estado real da pedaleira e volume do preset.
- Setlists, partilha por código/QR, PT/EN, tema claro/escuro, instalável e a funcionar sem internet.
- Lista de presets separada em “Criados na app” e “Na pedaleira”.

---

Desenvolvido ao longo de mais de 80 versões internas (V1–V81), sempre testadas numa Pocket Master real (firmware 1.3.3).
