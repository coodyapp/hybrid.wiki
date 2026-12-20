> Manual do Hybrid 0.44.0. Também no `hyt` (`g h`) e em https://hybrid.coody.app/manual/. Esta página é gerada a partir do manual que vem com o Hybrid; edições feitas aqui são substituídas na próxima versão.

# Manual do Hybrid

Tudo o que o Hybrid faz, um capítulo curto por área.

## Começando

O Hybrid organiza seus projetos, experimentos e agentes de IA no seu próprio computador. Ele tem três partes: `hybridd` (o daemon, um programa que fica rodando em segundo plano), `hy` (os comandos que você digita) e `hyt` (a tela que você usa no dia a dia).

```bash
curl -fsSL https://hybrid.coody.app/install.sh | sh
hy doctor
hy daemon start
hyt
```

**No hyt**

- `1` a `0` abrem as dez primeiras telas. `g` e depois uma letra abre qualquer tela, por exemplo `g p` para Projects.
- `Tab` vai para a próxima tela. `j` e `k` descem e sobem na lista. `Enter` abre os detalhes e `Esc` volta.
- `/` filtra a lista que você está vendo.
- `?` mostra as teclas da tela atual. `:` abre uma busca com todas as telas e ações.
- `g h` abre este manual. Nele, `j` e `k` escolhem o capítulo, `PgUp` e `PgDn` rolam o texto e `L` troca o idioma (a escolha fica guardada).
- `q` fecha o hyt. O daemon continua rodando.

**No terminal**

- `hy doctor` confere o seu computador e não muda nada.
- `hy daemon start` inicia o daemon. `hy daemon stop` encerra o daemon.
- `hy tui <screen>` abre o hyt direto em uma tela. Digitar só `hy` também abre o hyt.
- `hy version` mostra a versão instalada.

**Bom saber**

- O daemon nunca inicia sozinho. Você inicia quando quiser.
- A última linha do hyt sempre mostra as teclas que funcionam naquele momento.
- Este manual também está no site do Hybrid, em hybrid.coody.app/manual, e na wiki do GitHub, em github.com/coodyapp/hybrid/wiki.
- O próximo capítulo explica como instalar. Por enquanto o Hybrid está disponível só para o Omarchy.
- Na primeira vez, o hyt mostra uma animação curta de abertura e depois uma configuração guiada em sete passos curtos: ela inicia o daemon, confere este computador e ajuda a criar um workspace e a escolher suas pastas. Uma barra e uma lista mostram onde você está; `Enter` faz o que o passo pede, `←` e `→` mudam de passo e `s` pula. Aperte `m` nela para ler este manual. Em Settings (`g s`) dá para desligar a animação.
- No passo das pastas, quando `~/Work` ou `~/Work/tries` existe no seu computador, a configuração oferece a pasta: `1` ou `2` abre o formulário já preenchido. Nada é adicionado até você confirmar com `Enter`.
- Depois de concluir ou pular a configuração guiada, ela não volta. `hyt --intro` mostra de novo.

## Instalação

Por enquanto o Hybrid está disponível só para o Omarchy, o Linux baseado em Arch, em computadores x86_64 e arm64. macOS, outras distribuições Linux e Windows estão no roadmap. O daemon `hybridd`, o `hy` e o `hyt` são instalados juntos e precisam ficar na mesma pasta.

```bash
curl -fsSL https://hybrid.coody.app/install.sh | sh
```

- O instalador escolhe o arquivo do seu computador (x86_64 ou arm64), confere com o arquivo `.sha256` e coloca os três programas em `~/.local/bin`.
- Dá para ler o instalador antes: abra hybrid.coody.app/install.sh no navegador.
- Num Linux que não é o Omarchy o instalador para. `curl -fsSL https://hybrid.coody.app/install.sh | HYBRID_ALLOW_UNSUPPORTED=1 sh` faz ele seguir, por sua conta e risco: nada além do Omarchy é testado.
- `HYBRID_BIN_DIR` escolhe outra pasta e `HYBRID_VERSION` outra versão.
- No macOS e no Windows ainda não há o que instalar.

**À mão**

Baixe o arquivo do seu computador na página de releases, github.com/coodyapp/hybrid/releases, e coloque os três programas numa pasta que esteja no seu `PATH`:

```bash
sha256sum -c hybrid-<version>-x86_64-unknown-linux-gnu.tar.gz.sha256
tar -xzf hybrid-<version>-x86_64-unknown-linux-gnu.tar.gz
cd hybrid-<version>-x86_64-unknown-linux-gnu
install -m 755 hybridd hy hyt ~/.local/bin/
```

- Num computador arm64, use o arquivo com `aarch64` no nome. `uname -m` diz qual é o seu.
- Cada arquivo tem um arquivo `.sha256` ao lado. A primeira linha acima confere se o download está completo e sem alterações.

**Depois de instalar**

- `hy version` mostra a versão. `hy doctor` confere o seu computador e diz, na linha `platform.support`, se ele é a plataforma suportada. `hy daemon start` inicia o daemon. Depois digite `hyt`.

**Atualizar e remover**

- Para atualizar, rode o instalador de novo, depois `hy daemon stop` e `hy daemon start`.
- Para remover, pare o daemon e apague os três arquivos.
- Remover os programas mantém os seus dados: configurações em `~/.config/hybrid`, o banco e os backups em `~/.local/share/hybrid`, logs e o estado da tela em `~/.local/state/hybrid`. Apague essas pastas você mesmo só se quiser começar do zero.

**Vindo do Hybrid OS**

- Até a versão 0.41.0 o Hybrid se chamava Hybrid OS e guardava suas pastas com o nome `hybrid-os`. Na primeira vez que o `hy`, o `hyt` ou o `hybridd` novo inicia, essas pastas mudam para o nome novo, `hybrid`. Nada é apagado e nada se perde.
- Se o daemon antigo ainda estiver rodando, rode `hy daemon stop` e depois `hy daemon start`: o `hy` novo para o daemon antigo primeiro.
- Se existirem uma pasta antiga e uma nova, o Hybrid usa a nova, deixa a antiga como está e avisa você. O `hy doctor` mostra isso na linha `legacy.directories`. Uma pasta nova vazia não atrapalha: a antiga entra no lugar dela.
- Se a pasta de dados nova existe mas os seus dados ainda estão na antiga, nada inicia: o Hybrid diz qual pasta mover, para você nunca cair numa instalação vazia.
- Sessões de agentes que estavam abertas antes da atualização continuam rodando. Feche e abra de novo para o hyt mostrar o estado delas.
- O pacote antigo do Homebrew fica na versão 0.41.0 e não é mais atualizado.

**Bom saber**

- No Linux ainda não há sandbox verificado para as Runs supervisionadas de agentes (veja o capítulo Agentes). Sessões e tarefas não dependem disso.

## Atualizações

O Hybrid pode avisar quando sai uma versão nova. Ele nunca se atualiza sozinho: ele diz o que rodar.

**No hyt** (`g s`, a tela Settings)

- Check for updates: `Enter` ou `Space` liga. A partir daí, no máximo uma vez por dia, o daemon pergunta ao site do Hybrid qual é a versão mais nova. A configuração guiada também oferece isso, com `u`.
- `c` confere na hora, mesmo com a opção desligada.
- Quando existe uma versão mais nova, a linha de cima mostra `↑` e a versão, e a tela About (`g b`) diz como atualizar.

**No terminal**

- `hy update check` pergunta ao site agora e diz se existe versão mais nova e como obtê-la.
- `hy update status` mostra o que o daemon soube da última vez, sem perguntar de novo.

**Bom saber**

- Vem desligado. Nada é perguntado até você ligar a opção ou rodar `hy update check`.
- Só o daemon pergunta, e só pergunta qual é a versão mais nova: nada sobre você ou o seu computador é enviado.
- Para atualizar, siga o capítulo Instalação: rode o instalador de novo, depois `hy daemon stop` e `hy daemon start`.
- Onde ainda não há download para o seu sistema, como no macOS, o Hybrid diz que saiu uma versão e que não há o que instalar.

## Workspaces

Um workspace é uma caixa que agrupa seus projetos, por exemplo um para o trabalho e outro para assuntos pessoais.

**No hyt** (`2` ou `g w`)

- `n` cria um workspace.
- `Enter` faz as outras telas mostrarem só o workspace selecionado. `x` volta a mostrar todos.
- `A` arquiva o workspace selecionado.
- `/` filtra a lista.

**No terminal**

- `hy workspace list` lista seus workspaces.
- `hy workspace create <name>` cria um workspace.
- `hy workspace archive <workspace>` arquiva um workspace.

**Bom saber**

- Arquivar só muda uma marcação dentro do Hybrid. Nenhum arquivo é apagado.

## Discovery

O Discovery olha dentro das pastas que você escolher (chamadas de roots) e lista o que encontra. Você decide o que vira projeto.

**No hyt** (`5` ou `g i`)

- `h` e `l` trocam de aba: Suggestions, Candidates, Roots, Moves. `S` inicia uma varredura.
- Roots: `n` adiciona uma pasta, `X` remove, `I` importa as roots escritas no `config.toml` e `K` limpa itens que sumiram há muito tempo.
- O formulário do `n` pede o caminho e o tipo: `projects` ou `experiments`. `←` e `→` trocam o tipo.
- A aba Roots também diz se o Hybrid está vigiando cada root: `watching`, `watch partial`, `watch failed` ou `watch off`. Um `!` na frente de uma root quer dizer que a vigilância não cobre a root inteira; selecione a root para ler o motivo. `(auto)` depois de uma varredura quer dizer que foi a vigilância que a iniciou.
- Com mais de um workspace e nenhum selecionado, o mesmo formulário também pede o workspace. `Tab` alterna entre Workspace e Kind, e `←` e `→` trocam o que está em foco.
- Suggestions: `a` aceita, `s` diz que as pastas não pertencem ao mesmo projeto e `i` ignora. `H` mostra as decisões anteriores e `u` desfaz uma delas.
- Candidates: `a` anexa a pasta a um projeto.
- Moves: quando uma pasta foi movida ou renomeada, `a` liga a pasta de novo ao projeto dela (Reassociate) e `x` rejeita a proposta.

**No terminal**

- `hy discoveries add-root <path> --workspace <workspace>` adiciona uma pasta para ser examinada. `--kind` diz o que ela guarda: `projects` (o padrão) ou `experiments`.
- `hy discoveries roots` lista suas roots, se cada uma está sendo vigiada e a última varredura.
- `hy projects scan` inicia uma varredura das suas roots.
- `hy discoveries suggestions` lista as sugestões. `hy discoveries accept <suggestion-id> --name <name>` aceita uma delas como projeto novo.
- `hy discoveries list` lista os candidatos (pastas encontradas, mas ainda não anexadas).
- `hy discoveries matches` lista as pastas movidas ou renomeadas. `hy discoveries reassociate <id>` refaz a ligação de uma delas.
- `hy discoveries import-roots` e `hy discoveries compact` mostram primeiro um plano. Acrescente `--yes` para aplicar.

**Bom saber**

- Nada é anexado automaticamente. A varredura só lê: ela nunca grava dentro das suas pastas.
- O Hybrid vigia suas roots. Quando uma pasta aparece, some ou muda de nome perto do topo de uma root, ele varre essa root sozinho alguns segundos depois. Ainda assim não anexa nada: quem decide é você.
- Isso vale também para o que mudou com o Hybrid parado. Quando o daemon sobe, ele varre as roots que mudaram nesse meio-tempo, uma de cada vez. Uma root que você nunca varreu espera pela sua primeira varredura (`hy projects scan`).
- Para desligar a vigia, escreva `watch_roots = false` em `[discovery]` no `config.toml`. Aí a varredura só acontece quando você pede.
- O tipo `mixed` não é mais oferecido. Uma root que tem esse tipo continua funcionando, exatamente como `projects`.
- O Reassociate só atualiza os registros do Hybrid. Nada é movido no disco.
- Remover uma root não mexe na pasta.

## Projetos

Um projeto é uma ou mais pastas que você escolheu acompanhar. O Hybrid mostra o que há nele e como está o repositório Git.

**No hyt** (`3` ou `g p`)

- `Enter` abre os detalhes. `h` e `l` trocam de aba: Overview, Resources, Git.
- `n` cria um projeto novo: digite o nome, e escolha o workspace e a root só quando houver mais de um. `Git init` fica desligado, a não ser que você mude para `yes`. Depois o hyt mostra a pasta que vai criar. O primeiro `Enter` registra uma aprovação e não cria nada; o `Enter` seguinte aprova e cria o projeto.
- Aba Resources: `x` desanexa uma pasta do projeto.
- Aba Git: `v` alterna entre três visões. Status lista os arquivos alterados: `d` mostra o diff (o que mudou) de um arquivo e `D` mostra o diff do que já está preparado para commit. History lista os commits, e mais aparecem conforme você desce. Branches lista as branches com o último commit e quanto estão à frente ou atrás; `a` inclui as remotas.
- Com a aba Git aberta, ela se atualiza sozinha: um commit, uma troca de branch ou um arquivo editado aparecem em menos de um segundo. A aba mostra `● live`. `r` atualiza à mão.
- `A` arquiva o projeto.
- `R` roda agentes, `O` abre uma sessão e `C` procura CVEs no projeto. Veja os capítulos de cada um.

**No terminal**

- `hy projects list` lista seus projetos. `hy projects show <project>` mostra um deles.
- `hy projects new <name> --workspace <workspace>` cria uma pasta nova e vazia na sua root de projetos e a registra como projeto. Ele mostra o que vai criar e pede uma aprovação. Acrescente `--git` para iniciar um repositório Git na pasta, ou `--root <root>` para escolher a root.
- `hy projects attach <candidate-id> --new <name>` transforma uma pasta encontrada em um projeto novo.
- `hy projects detach <project> --resource <resource>` tira uma pasta de um projeto.
- `hy projects archive <project>` arquiva um projeto.
- `hy projects git <project>` mostra o estado do Git. `hy projects diff <checkout-id> <path-token>` mostra o diff de um arquivo.
- `hy projects log <project>` lista os commits, uma página por vez (`--cursor` mostra a próxima). `hy projects branches <project>` lista as branches; acrescente `--remote` para as remotas.
- `hy projects watch <project>` imprime uma linha a cada mudança na pasta, até Ctrl-C.

**Bom saber**

- A visão do Git é só leitura. O Hybrid nunca faz commit, push nem altera o seu repositório.
- Desanexar e arquivar não apagam nenhum arquivo.
- Um projeto novo é sempre uma pasta nova. Nada que já existe é sobrescrito nem aproveitado.
- Vigiar só percebe que algo mudou; aí o Hybrid lê o estado do Git de novo. No máximo 8 pastas são vigiadas ao mesmo tempo.
- Para anexar uma pasta pelo hyt, use a aba Candidates do Discovery.

## Experimentos e promoção

Um experimento é uma pasta de teste encontrada dentro de uma root de experimentos. A promoção transforma um experimento em um projeto de verdade.

**No hyt** (`4` ou `g e`)

- `h` e `l` trocam de aba: Experiments, Plans, Promotions.
- `p` promove o experimento selecionado: preencha o formulário, leia o plano e então `a` aprova e executa.
- `n` cria um experimento novo: digite o nome. O hyt mostra a pasta que vai criar, com a data de hoje no nome, como `2026-11-12-<name>`. Depois ele pede uma aprovação, do mesmo jeito que em um projeto novo.
- `A` arquiva o experimento.
- Aba Plans: `v` confere um plano de novo e `X` cancela o plano.
- Aba Promotions: `c` cancela uma promoção em andamento. Se alguma parou no meio, `i` examina o que houve, `p` registra um plano de recuperação e `E` aprova e executa esse plano.

**No terminal**

- `hy experiments list` lista seus experimentos.
- `hy experiments new <name>` cria uma pasta nova e vazia na sua root de experimentos, com a data de hoje no nome, como `2026-11-12-<name>`. Ele mostra o que vai criar e pede uma aprovação.
- `hy experiments promote <experiment-id> --name <name> --workspace <workspace> --strategy <strategy>` cria um plano. A estratégia é keep (manter no lugar), move (mover) ou copy (copiar).
- `hy promotions plans show <plan-id>` mostra um plano.
- `hy promotions execute <plan-id> --approval <approval-id>` executa um plano aprovado.
- `hy promotions list` lista as promoções. `hy promotions show <operation-id>` mostra uma delas.
- `hy promotions recovery inspect <operation-id>` explica o que aconteceu com uma promoção que parou no meio.

**Bom saber**

- Um experimento nunca é promovido nem apagado automaticamente.
- O nome com a data segue a ferramenta `try`. Para as duas usarem a mesma pasta, aponte o `try` para a sua root de experimentos, por exemplo com `TRY_PATH=~/Work/tries`.
- Promover só cria um plano. Nada é movido ou copiado antes de você aprovar.
- Se uma promoção para no meio, o Hybrid não conserta sozinho. Ele mostra o que aconteceu e pede uma nova aprovação.

## Aprovações e auditoria

Ações sensíveis esperam o seu sim. A auditoria é o histórico de quem mudou o quê.

**No hyt** (`8` ou `g a`)

- `a` aprova e `x` rejeita o pedido selecionado, depois de uma prévia.
- `v` mostra o pedido inteiro.
- `E` aprova e já continua a ação (só para pedidos de agentes e de permissões).
- `C` retira um pedido pendente.
- `L` abre o registro de auditoria. Nele, `o` filtra pelo resultado e `F` abre mais filtros.

**No terminal**

- `hy approvals list` lista o que está esperando por você.
- `hy approvals show <approval-id>` mostra um pedido.
- `hy approvals approve <approval-id>` aprova o pedido. `hy approvals reject <approval-id>` rejeita.
- `hy audit list` mostra o histórico, do mais recente para o mais antigo.

**Bom saber**

- Só uma pessoa pode aprovar. Agentes não aprovam nada, nem os próprios pedidos.
- Uma aprovação vale para uma ação exata, é usada uma única vez e expira depois de um tempo.
- Quando um comando responder que precisa de aprovação, aprove e repita o comando com `--approval <approval-id>`.

## Permissões

Permissões são regras que deixam o Hybrid mais rígido que o normal, ou mais flexível por pouco tempo.

**No hyt** (`g l`)

- `A` cria uma regra.
- `R` revoga a regra selecionada.
- `e` explica o que o Hybrid decidiria para uma ação, e por quê.
- `H` mostra todas as regras, inclusive as vencidas e as revogadas.

**No terminal**

- `hy permissions list` lista as regras ativas.
- `hy permissions create --effect <effect> --reason <reason>` propõe uma regra.
- `hy permissions revoke <policy-id>` revoga uma regra.
- `hy permissions explain <method>` mostra o que seria decidido. Não executa nada.

**Bom saber**

- Criar ou revogar uma regra precisa de aprovação. A primeira chamada registra o pedido. Repita com `--approval <approval-id>`.
- Uma regra que flexibiliza algo sempre tem data para acabar. Ações destrutivas nunca ficam automáticas.

## Backups

Um backup é uma cópia do banco de dados do Hybrid (`hybrid.db`). Ele guarda os registros do Hybrid, não os arquivos dos seus projetos.

**No hyt** (`6` ou `g o`, a tela Doctor)

- `b` cria um backup agora.
- `[` e `]` escolhem um backup.
- `v` verifica o backup escolhido.

**No terminal**

- `hy backup create` cria um backup agora.
- `hy backup list` lista os backups, do mais recente para o mais antigo.
- `hy backup verify <name>` confere se um backup está íntegro.
- `hy backup restore <name>` mostra o que a restauração faria. Acrescente `--yes` para restaurar de verdade.

**Bom saber**

- A restauração só funciona com o daemon parado. Rode `hy daemon stop` antes.
- Não dá para restaurar pelo hyt. Use o terminal.
- Antes de atualizar o próprio banco de dados, o Hybrid faz um backup sozinho.

## Dependências

Dependências são as outras ferramentas que o Hybrid pode usar, como ai-memory, ai-jail, yazi, tmux e os programas de agentes. Aqui você encontra essas ferramentas, escolhe qual cópia usar e, se quiser, instala uma cópia privada.

**No hyt** (`0` ou `g n`)

- `d` procura as ferramentas no seu computador e confere cada uma.
- `[` e `]` escolhem uma instalação. `s` seleciona a instalação escolhida.
- `I` planeja uma instalação, `u` uma atualização e `b` um rollback (voltar à versão anterior). `Enter` no plano aprova e aplica.
- `O` mostra as operações, `T` os serviços em execução e `M` o estado do ai-memory.
- `c` compara o que está instalado com o lock (a sua lista revisada), sem usar a rede.

**No terminal**

- `hy dependencies list` lista as ferramentas conhecidas.
- `hy dependencies doctor` encontra e confere as instalações.
- `hy dependencies select <dependency> --installation <installation>` escolhe qual cópia usar.
- `hy dependencies install --plan <dependency>` planeja uma instalação privada. `hy dependencies apply <plan-id> --approval <approval-id>` aplica o plano.
- `hy dependencies runtimes list` lista os serviços em execução.
- `hy dependencies memory status` mostra o estado do ai-memory.

**Bom saber**

- O Hybrid nunca altera uma ferramenta instalada por você ou pelo sistema. Ele só instala cópias privadas, com plano e aprovação.
- Downloads vêm desligados, e o lock começa vazio: nada pode ser instalado até você acrescentar itens a ele.
- Iniciar o ai-memory como serviço vem desligado (`allow_managed_services`). Serviços que você mesmo iniciou aparecem na lista, mas nunca são parados nem alterados.

## Agentes

Agentes são programas de IA que escrevem código, como o Claude Code e o Codex. O Hybrid roda cada agente em uma cópia separada do seu projeto, e você revisa o resultado antes que qualquer coisa chegue aos seus arquivos.

**No hyt** (`7` ou `g r` para Runs, `g t` para Integration)

- Em Projects, `R` abre o formulário passo a passo: escreva a tarefa, escolha a entrada, leia o plano e aprove.
- Em Runs, `i` examina uma Run, `e` mostra os eventos, `v` mostra o patch (o que o agente mudou) e `c` cancela. `T` mostra as tarefas.
- `m` marca as Runs concluídas e `I` planeja a integração delas (juntar os resultados).
- Em Integration, `d` mostra o diff de uma Run e `v` o resultado combinado.
- `V` roda as verificações que você declarou, e `a` aplica o resultado no seu projeto depois da sua aprovação.

**No terminal**

- `hy agents list` mostra os agentes e se uma Run pode começar.
- `hy agents task create --project <project> --title <title>` cria uma tarefa.
- `hy agents snapshot plan --project <project> --checkout <checkout>` congela a entrada que o agente vai receber.
- `hy agents group plan --snapshot <snapshot> --task <task>` planeja as Runs. `hy agents group enqueue <plan-id> --approval <approval-id>` inicia as Runs.
- `hy agents runs` lista as Runs. `hy agents diff <run-id>` mostra o que uma Run mudou.
- `hy agents integrate plan --project <project> --checkout <checkout> --run <run-id>` planeja a integração. `hy agents integrate apply <plan-id> --approval <approval-id>` aplica.

**Bom saber**

- Uma Run trabalha em um clone isolado (uma cópia só dela). Ela nunca grava no seu projeto.
- Aplicar um resultado só altera arquivos na sua pasta de trabalho. Nunca faz stage, commit, stash nem push.
- Iniciar agentes exige que você habilite no `config.toml`: `allow_unverified_adapters` e, onde não há sandbox verificado (uma caixa fechada para o programa), também `allow_unsandboxed`.
- No Linux, o Omarchy incluído, ainda não há sandbox verificado. Uma Run supervisionada só inicia com `allow_unsandboxed`, e o agente trabalha com as suas permissões.

## Sessões

Uma sessão abre um agente dentro do seu próprio tmux (uma ferramenta que mantém janelas de terminal abertas), para você conversar direto com ele.

**No hyt** (`g x`)

- `o` abre uma sessão: escolha o projeto e o agente, leia a prévia e aprove. Em Projects, `O` faz o mesmo.
- `f` leva você até a sessão selecionada.
- `R` abre o formulário de novo, com o mesmo projeto e o mesmo agente.
- `F` esquece a sessão: ela sai da lista e o tmux não é tocado.
- `X` fecha a sessão, depois da sua aprovação.
- No formulário de abertura, `x` desliga o contexto do Hybrid só para essa sessão.
- `Enter` numa sessão mostra os detalhes dela, com o contexto do Hybrid e as últimas chamadas do agente. `C` revoga esse contexto, depois de uma confirmação.
- A lista põe primeiro os agentes que precisam de você: uma aprovação, uma pergunta e depois um resultado novo. `⚑` marca esses agentes, a coluna AGENT STATE diz o que cada um está fazendo e o item Sessions do menu conta quantos são.
- Settings › Notify me também manda uma notificação do sistema quando um agente precisa de você ou termina.

**No terminal**

- `hy sessions backends` mostra se o tmux está pronto.
- `hy sessions list` lista as sessões.
- `hy sessions open --project <project> --agent <agent>` mostra uma prévia e abre o agente.
- `hy sessions focus <link-id>` leva você até uma sessão.
- `hy sessions forget <link-id>` esconde a sessão. `hy sessions close <link-id>` fecha.
- `hy sessions wait <link-id> --for needs_approval` espera até o agente chegar nesse estado.
- `--no-context` em `hy sessions open` abre o agente sem o contexto do Hybrid.
- `hy sessions context <link-id>` mostra o contexto do Hybrid da sessão e as últimas chamadas do agente. `--revoke` encerra esse contexto.

**Bom saber**

- As sessões vêm desligadas. Para ligar, coloque `enabled = true` em `[sessions]` no `config.toml` e reinicie o daemon.
- Uma sessão não é uma Run supervisionada. O agente trabalha na pasta real do seu projeto, com as suas permissões, fora do sandbox.
- O agente roda com o próprio login (assinatura ou chave de API) e a própria configuração. O Hybrid só acrescenta um arquivo de configurações feito para aquela sessão, para o agente avisar quando está trabalhando, esperando por você ou terminou. Ele nunca envia seus prompts nem as respostas do agente. Para desligar, coloque `hooks = false` em `[sessions]`.
- O Hybrid nunca digita nada numa sessão. Ele só lê a tela se você colocar `screen_state = true` em `[sessions]`, e não guarda nada dela.
- Contexto do Hybrid: sessões do Claude Code e do Codex recebem ferramentas do Hybrid, somente leitura, sobre o próprio projeto. O agente pode ler o projeto e seus checkouts, o status, o histórico e as branches do Git, os experimentos promovidos, o relatório de CVE, as ferramentas que o Hybrid gerencia e este manual. Ele não pode mudar nada nem ver outros projetos. A prévia avisa quando uma sessão recebe esse contexto.
- Cada chamada fica registrada: ferramenta, resultado e tamanho, nunca o que foi pedido ou respondido. O acesso termina quando a sessão é fechada ou esquecida. Para desligar em todas as sessões, coloque `context = false` em `[sessions]`.

## Tarefas

Uma tarefa dá um trabalho a um agente na própria cópia do seu projeto: um worktree Git (uma segunda pasta de trabalho do mesmo repositório) numa branch só dela. Você continua trabalhando na sua pasta; o resultado só chega nela quando você aprova.

**No hyt** (`g x`)

- `n` começa uma tarefa: escolha o projeto e o agente, escreva um título e, se quiser, o primeiro pedido, leia a prévia e aprove. Uma aprovação cobre a branch, o worktree e a sessão do agente.
- As tarefas abertas aparecem no topo da lista de Sessions, com o que o agente está fazendo. `⚑` marca as que esperam por você.
- `f` leva você até a sessão da tarefa.
- `A` adiciona outro agente à tarefa selecionada, depois de prévia e aprovação. `[` e `]` selecionam um participante;
  `f` foca esse participante, `U` retoma a conversa dele e `X` fecha seu painel.
- `L` mostra a prévia e salva o layout dos painéis: `columns` (lado a lado), `rows` (empilhados) ou `tiled` (grade).
- `I` prepara a volta do resultado. Revise as mudanças e aplique em Integration (`g t`), depois da sua aprovação.
- `U` retoma a conversa do agente depois de reiniciar, na mesma pasta.
- `D` descarta a tarefa: o worktree é removido e a branch fica.

**No terminal**

- `hy tasks new --project <project> --agent <agent> --title <title> --prompt <request>` mostra uma prévia e começa a tarefa.
- `hy tasks list` lista as tarefas abertas. `hy tasks show <task-id>` mostra uma.
- `hy tasks integrate <task-id>` prepara a volta do resultado. Depois, `hy agents integrate preview <plan-id>` mostra as mudanças e `hy agents integrate apply <plan-id>` aplica.
- `hy tasks resume <task-id>` retoma a conversa. `hy tasks discard <task-id>` descarta a tarefa.
- `hy tasks add-agent <task-id> --agent <agent> --label <label> --prompt <request>` adiciona um participante.
- `hy tasks resume <task-id> --agent <participant-id>` retoma um participante. O id dele aparece em `hy tasks show <task-id>`.
- `hy tasks layout <task-id> --layout columns` salva e aplica um preset. `rows` e `tiled` também estão disponíveis.
- `--no-context` em new, add-agent ou resume abre o agente sem o contexto do Hybrid.
- `--preview` em add, resume ou layout só mostra a ação proposta. Escritas precisam de aprovação; use `--approval <id>` depois de aprová-la.

**Bom saber**

- Tarefas precisam das sessões ligadas (`enabled = true` em `[sessions]`).
- Os participantes compartilham o worktree da tarefa e podem editar os mesmos arquivos ao mesmo tempo. O rótulo reviewer não torna um agente somente leitura.
- Cada participante tem seu estado e sua conversa. A retomada está disponível atualmente para Claude Code com hooks ligados.
- Fechar um participante preserva os outros painéis. Descartar é recusado enquanto qualquer sessão no checkout da tarefa estiver ativa.
- A branch se chama `hy/<name>`. Os worktrees ficam na pasta de dados do Hybrid; `tasks_root` em `[sessions]` muda o lugar.
- Se você escolher outra pasta em `tasks_root`, ela precisa ser uma pasta de verdade (não um atalho/symlink), sua, e fechada para outros usuários. Se não for, a tarefa é recusada e a mensagem diz qual pasta corrigir. Se o problema for a permissão, `chmod 700 <folder>` resolve.
- A tarefa começa do seu último commit. Mudanças que você não fez commit ficam de fora.
- A volta do resultado só muda arquivos na sua pasta. O Hybrid nunca faz commit, merge ou push; você também pode fazer o merge da branch por conta própria.
- O descarte recusa enquanto a sessão está aberta e enquanto o worktree tem trabalho que não está salvo num commit. Arquivos ignorados no worktree são apagados junto.
- Por enquanto, retomar funciona com o Claude Code.

## Conectores

Conectores trazem informações de fora. Hoje existe o do GitHub, só para leitura: repositório, issues, pull requests e execuções de workflow.

**No hyt** (`9` ou `g c`)

- `p` mostra os provedores. Ali, `e` liga um provedor, `x` desliga, `K` guarda o seu token e `n` conecta uma conta.
- Em uma conexão, `a` concede uma permissão de leitura e `b` vincula um repositório a um projeto.
- `o` lê o repositório selecionado.
- `v` verifica a conexão.
- `D` desconecta e `Z` limpa as cópias guardadas do que já foi lido.

**No terminal**

- `hy connectors enable <provider> --workspace <workspace>` liga um provedor em um workspace.
- `hy connectors secret-store` mostra o comando que guarda o seu token.
- `hy connectors connect <provider> --workspace <workspace> --secret-service <service> --secret-account <account>` conecta uma conta.
- `hy connectors grant <connection> <capability>` concede uma permissão de leitura.
- `hy connectors bind <connection> --project <project> --repo <repo>` vincula um repositório a um projeto.
- `hy connectors read <binding> <collection>` lê os dados. `hy connectors list` lista as suas conexões.

**Bom saber**

- O seu token fica no cofre de senhas do seu sistema. Ele nunca é digitado no `hy` nem salvo no `config.toml`.
- Conectores só leem. O Hybrid não grava nada no GitHub.
- Desconectar não cancela o token no GitHub. Se precisar, faça isso no próprio GitHub.

## CVEs

Uma CVE é uma falha de segurança conhecida publicamente. O Hybrid mostra um feed de novas CVEs e pode conferir se os pacotes dos seus projetos foram afetados.

**No hyt** (`g v`)

- `u` mostra só os itens não lidos, `h` só os que afetam os seus projetos e `s` filtra pela gravidade.
- `m` marca um item como lido e `M` marca todos.
- `S` busca itens novos agora. `P` liga ou desliga a busca automática.
- `C` verifica todos os projetos. Antes, mostra exatamente o que seria enviado.
- `O` alterna entre o feed e os relatórios de verificação.

**No terminal**

- `hy cve feed` mostra o feed. `hy cve show <id>` mostra um item.
- `hy cve sync` busca itens novos agora.
- `hy cve polling <state>` liga ou desliga a busca automática.
- `hy cve scan --project <project>` verifica um projeto. Mostra a lista que seria enviada e depois pergunta.
- `hy cve reports` lista os relatórios de verificação. `hy cve status` mostra o estado do feed.

**Bom saber**

- As CVEs vêm desligadas. Nada vai para a rede até você ligar o provedor `cve-now` com `hy connectors enable <provider> --workspace <workspace>`.
- Uma verificação envia só o nome e a versão dos pacotes que vêm de registros públicos, e só depois que você confirma a lista. Nenhum arquivo, caminho ou nome de projeto é enviado.

## Skills

Uma skill é uma pasta de instruções que um agente pode usar. O Hybrid deixa você revisar uma skill, confiar nela e escolher onde ela fica disponível.

**No hyt** (`g k`)

- `A` adiciona uma fonte (uma pasta com skills). `O` mostra as fontes.
- `S` examina a fonte de novo.
- `v` mostra o conteúdo para você revisar.
- `t` confia na versão revisada, `u` suspende e `X` revoga.
- `b` deixa uma skill confiável disponível em tudo, em um workspace ou em um único projeto. `U` desfaz isso.

**No terminal**

- `hy skills add-source <path>` registra uma pasta de skills. `hy skills scan <source>` lê a pasta.
- `hy skills list` lista as skills. `hy skills revision <revision> --content` imprime uma delas para revisão.
- `hy skills trust <revision> --digest <digest>` confia naquela versão exata.
- `hy skills bind <skill> --revision <revision> --scope <scope>` deixa a skill disponível.
- `hy skills effective --project <project>` mostra quais skills um projeto recebe.

**Bom saber**

- O Hybrid nunca executa uma skill. Ele só lê os arquivos e compara.
- A confiança vale para uma versão exata. Se os arquivos mudarem, a nova versão começa como não revisada.
- Um agente só recebe as skills que você indicar ao planejar a Run dele.

## Servidores MCP

Um servidor MCP é um pequeno programa local que oferece ferramentas aos agentes. O Hybrid guarda a lista dos servidores e das ferramentas que você revisou.

**No hyt** (`g m`)

- `A` registra um servidor. Nada é iniciado.
- `t` confia na configuração. `e` liga o servidor e `x` desliga.
- `R` inicia o servidor só para ler a lista de ferramentas dele (o catálogo). Isso precisa de aprovação.
- `v` mostra os itens do catálogo e `a` aprova o catálogo.
- `c` classifica uma ferramenta para que os agentes possam usá-la. `D` confere o servidor sem iniciá-lo.

**No terminal**

- `hy mcp register <key> --executable <path>` registra um servidor. `hy mcp list` lista os servidores.
- `hy mcp trust <server> --digest <digest>` confia na configuração.
- `hy mcp refresh <server>` inicia o servidor e lê o catálogo (precisa de aprovação).
- `hy mcp approve <catalog> --digest <digest>` aprova um catálogo.
- `hy mcp classify <catalog> --tool <tool> --effect <effect> --digest <digest>` libera uma ferramenta de leitura nas Runs de agentes.
- `hy mcp doctor <server>` confere um servidor sem iniciá-lo.

**Bom saber**

- Registrar não inicia nada. Um servidor só é iniciado com a sua aprovação.
- Aprovar um catálogo não libera as ferramentas dele. Cada ferramenta precisa ser classificada, e só ferramentas de leitura são aceitas.
- Nenhuma senha ou token do seu computador é passado a um servidor MCP.

## Saúde e status

Aqui você vê se está tudo funcionando e o que está esperando por você.

**No hyt** (`1` ou `g d` para Dashboard, `6` ou `g o` para Doctor, `g b` para About)

- O Dashboard mostra o daemon e os números de cada área, como projetos e aprovações pendentes. `S` inicia o daemon e `X` encerra o daemon, depois de uma confirmação.
- `V` no Dashboard mostra as versões.
- O Doctor lista cada verificação com uma dica. `r` roda as verificações de novo e `c` mostra as capacidades.
- O About mostra as versões, a licença e os caminhos em uso.

**No terminal**

- `hy status` mostra em poucas linhas o daemon e o que precisa de você. `hy status --short` imprime uma linha só.
- `hy doctor` confere o seu computador e não muda nada.
- `hy daemon status` pergunta ao daemon como ele está.
- `hy capabilities` lista o que este daemon consegue fazer aqui, e o motivo quando não consegue.
- `hy events tail` mostra os eventos conforme acontecem. Acrescente `--follow` para continuar acompanhando.

**Bom saber**

- Tudo isso é só leitura. Conferir nunca muda nada.
- Quando o daemon está fora do ar, o hyt continua aberto e se reconecta sozinho quando o daemon volta.

## Configuração

As suas preferências ficam na tela Settings do hyt. As configurações do daemon ficam em um único arquivo de texto, o `config.toml`, e ainda não existe editor para ele.

**No hyt** (`g s`)

- Skip intro: `Enter` ou `Space` desliga a animação de abertura ou liga de novo. Fica guardado só para você, no `ui-state.toml`.
- Com Skip intro ligado, `hyt --intro` ainda mostra a animação uma vez. A configuração guiada não muda.
- Check for updates: no máximo uma vez por dia, o daemon pergunta ao site do Hybrid qual é a versão mais nova (veja o capítulo Atualizações). `c` confere na hora.
- Notify me: uma notificação do sistema quando um agente numa sessão precisa de você ou termina. Ela diz só o agente e o projeto. Vem desligada.
- `j` e `k` escolhem a linha.

**Bom saber**

- O arquivo normalmente é `~/.config/hybrid/config.toml`. Se ele não existir, o Hybrid usa os valores padrão.
- O Hybrid nunca cria nem altera esse arquivo. É você quem edita.
- Depois de uma mudança, reinicie o daemon com `hy daemon stop` e `hy daemon start`. O `hy doctor` avisa se o arquivo tiver algum problema.
- O hyt destaca as coisas no verde do Hybrid. Se ficar difícil de ler em um terminal de fundo claro, escreva `accent = "terminal"` em `[ui]` no `config.toml` e abra o hyt de novo: ele passa a usar a cor do seu terminal.

## Completions do shell

As completions fazem o seu shell completar os comandos do `hy` quando você aperta `Tab`.

```bash
hy completions zsh > ~/.zfunc/_hy
source <(hy completions bash)
```

**No terminal**

- `hy completions <shell>` imprime o script para o seu shell: bash, zsh, fish, elvish ou powershell.

**Bom saber**

- O comando só imprime texto. Ele não instala nada: você escolhe onde salvar o script.

## O que o Hybrid nunca faz sozinho

O Hybrid mostra e propõe. Quem decide é você. Estas regras valem em todas as áreas.

**Bom saber**

- Ele nunca anexa uma pasta a um projeto. A varredura só lê e lista, também quando o Hybrid a inicia porque uma root mudou.
- Ele nunca cria uma pasta nos seus diretórios sem a sua aprovação e nunca grava por cima de uma que já existe.
- Ele nunca promove, move, copia ou apaga um experimento ou uma pasta de projeto sem um plano aprovado por você.
- Ele nunca faz commit, push nem altera os seus repositórios Git. O resultado de um agente só chega à sua pasta de trabalho quando você aplica.
- Ele nunca deixa um agente gravar no seu projeto durante uma Run. Cada Run trabalha no próprio clone isolado.
- Ele nunca executa uma skill, e nunca inicia um servidor MCP, uma sessão ou um serviço gerenciado sem a sua aprovação.
- Ele nunca envia nada para a rede sem que você tenha ligado a função. Conectores e CVEs só funcionam se você ativar, e os tokens ficam no cofre de senhas do seu sistema.
- Ele nunca instala nem atualiza uma ferramenta por conta própria, e nunca mexe em uma ferramenta que você instalou.
- Ele nunca aprova no seu lugar. Só uma pessoa pode aprovar, e toda mudança fica registrada na auditoria.
