# Registro de decisões técnicas (ADR simplificado)

## ADR-000 — Critérios iniciais (09/11/2026)

**Status:** Proposta inicial, a validar no repositório real.  
**Decisão:** Claude Code orquestra especialistas; Graphify apoia consultas estruturais; dados operacionais permanecem em armazenamento separado, com camadas raw/staging/curated/analytics quando necessário.  
**Justificativa:** reduzir releitura de repositórios e permitir qualidade e rastreabilidade.  
**Riscos:** custo por subagente, inferências no grafo, vazamento de dados se indexados externamente, duplicação de ferramentas existentes.  
**Próxima ação:** diagnóstico do repositório antes de qualquer implementação.

---

## ADR-001 — Motor demonstrativo de consolidação DEMO-4A (10/11/2026)

**Situação:** primeiro módulo funcional. Usa só dados fictícios. O ambiente tem Python 3.14 com a biblioteca padrão, sem pandas, pytest nem tzdata.
**Alternativas:** pandas/duckdb (exigem instalação); banco local (fora do escopo); biblioteca padrão.
**Decisão:**
- **Pacote e testes:** `src/consolidacao/`, só com a biblioteca padrão (`csv`, `decimal`, `hashlib`, `zoneinfo`, `json`), testado com `unittest`.
- **Fontes:** as fixtures ficam em `tests/fixtures/demo_4a/`, porque `data/raw` é protegido.
- **Saídas:** vão para `data/{staging,curated,analytics}/demo_4a/<lote>/` e `outputs/demo_4a/<lote>/`, fora do Git.
- **Fuso:** America/Sao_Paulo quando houver base de fusos; senão, UTC−03:00 fixo, registrado no manifesto.
**Responsável:** orquestrador; implementação pelo `desenvolvedor-sistemas`; auditoria pelo `auditor-independente`.
**Impactos:** nenhum arquivo protegido nem dependência nova. As regras valem só para a demonstração (3E §12 continua pendente).
**Evidências:** suíte `tests/test_consolidacao_*.py`, gabarito independente `tests/fixtures/demo_4a/gabarito.json` e parecer do auditor.
**Reversão:** apagar `src/consolidacao/`, `scripts/executar_demo_4a.py`, `tests/fixtures/demo_4a/` e os testes; reverter as seções dos documentos.

**Registro da validação (10/11/2026):**
- **Processo:**
  - O gabarito foi calculado à mão pelo `qualidade-dados`, sem ver o `LEIAME.md` nem o código.
  - A implementação e os testes foram escritos por agentes distintos, cada um sem acesso ao trabalho do outro. A evidência vem dos registros de execução:
    - O implementador fez 0 leituras do gabarito, do `LEIAME.md` e dos testes.
    - O autor dos testes só listou nomes de arquivos em `src/` (`ls`), sem abrir conteúdo.
  - O `auditor-independente` recalculou às cegas (etapa 1), sem acesso ao gabarito, às saídas ou aos testes, e chegou aos mesmos números, inclusive o lote.
  - Limitação de independência: os "Esclarecimentos" do contrato vieram das ambiguidades levantadas pelo gabarito, então a interpretação do gabarito entrou na especificação usada pela implementação.
- **Correções feitas:**
  - Um teste foi corrigido. Ele confundia o valor obrigatório `fallback_utc-03:00` com um horário; a exceção vale só para esse enumerado.
  - Um teste foi acrescentado para a saída redirecionada para fora da raiz por junção ou link simbólico.
  - A reconciliação ganhou 5 verificações (achados B1 e B2 do auditor): o indicador de faturamento publicado tem de bater com a soma do curated, e os indicadores de contagem publicados têm de bater com o status das linhas.
  - O grão de `registros_fora_periodo` foi corrigido no dicionário.
- **Decisões da implementação mantidas** (o contrato admite essas leituras; nenhuma afeta as fixtures):
  - **Quantidades na deduplicação:** são comparadas pelo valor numérico (`1` = `1.0`); preço e valor, como texto.
  - **Lote:** usa `nome:sha256` em lista ordenada, unida por LF e sem LF final.
  - **Cópias descartadas:** recebem `DUPLICATA_EXATA` como causa e motivo principal.
  - **Rejeição do lote:** acontece também com BOM e com erro de parsing CSV.
  - **CONVERTE_FUSO:** é registrado mesmo quando o horário local não muda.
  - **Instantes perto do limite do fallback:** são recusados de forma conservadora entre 02:00Z e 03:00Z de 2019-02-17.
- **Pendentes de definição antes de dados reais:**
  - **M1:** se uma unidade em quarentena "existe no cadastro".
  - **B8:** se um preço ou valor inteiro sem ponto (`4`) é aceito.
  - **B12:** se a ausência de vendas válidas gera indicador zero ou nenhum.
  - **Comparação na deduplicação:** se deve ser textual ou numérica.
  - **Separador do lote** no contrato.
  - **Publicação:** a troca das 4 camadas não é atômica se o processo for morto no meio, e as pastas `demo_4a` vazias continuam existindo depois de um erro na publicação.
- **Parecer do `auditor-independente`:** APROVADO para o escopo demonstrativo (só fixtures fictícias), com condicionantes.
- **Riscos residuais (severidade Baixa)** — R1 a R4 serão tratados na **Fase 4B**:
  - **R1:** a `taxa_inconsistencia` publicada não é reconciliada.
  - **R2:** uma linha de faturamento de empresa sem vendas válidas não seria detectada pela reconciliação.
  - **R3:** não há teste gravado que provoque `ReconciliacaoFalhou` nem o código de saída 3 da linha de comando.
  - **R4:** o caminho com `zoneinfo` e horário de verão não foi testado; o ambiente não tem `tzdata`, e o teste fica ignorado.
  - **R5:** as fixtures e o gabarito não estavam versionados. Fica resolvido com o commit desta versão.

**Atualização FASE 4B (16/11/2026):** implementação autorizada pelo usuário, ainda **sem commit**.
- **B12 decidido:** recorte sem venda `VALIDO` não gera linha, e ausência não é zero. Está documentado no contrato e no dicionário, e a reconciliação acusa linha indevida, inclusive de valor zero.
- **R1 tratado:**
  - **Nova verificação:** `indicadores_taxa_<entidade>`, por aritmética inteira e independente do cálculo em Decimal.
  - **Relatório:** usa a taxa publicada e reconciliada.
- **R2 tratado:**
  - **Novas verificações:** `indicadores_chaves_<indicador>` (5 indicadores) e `indicadores_catalogo`, com esperados recalculados a partir do staging.
  - **Correções da auditoria (achados D1 e D2):**
    - **O que passava:** a primeira auditoria publicou linhas de contagem e de taxa com empresa preenchida, além de lote, período, fórmula e fonte adulterados.
    - **Catálogo:** `indicadores_catalogo` passou a conferir a identidade completa de cada linha (chaves, unidade do valor, lote e período).
    - **Metadados:** entrou `indicadores_metadados`, para fórmula, grão, filtro e fonte por (indicador, entidade).
  - **Total:** a reconciliação passou de 21 para 32 verificações.
- **R3 tratado:** com testes de falha provocada por mock, na API e na linha de comando, que devolve o código 3. Não é publicado nada, o lote anterior fica intacto e não sobram resíduos. O código de publicação não foi alterado.
- **R4 tratado:** com o arquivo TZif da base IANA 2026c, de domínio público (`tests/fixtures/tzif/PROVENIENCIA.md`), e `PYTHONTZPATH` absoluto em subprocesso. São testados o horário de verão de 2000 a 2018, os limites de novembro de 2018 e fevereiro de 2019, e o fallback forçado.
- **Pendentes mantidos:** M1, B8, comparação na deduplicação, separador do lote e atomicidade da publicação.
- **Parecer do `auditor-independente`:** na primeira rodada, PENDENTE (achados D1, D2, D3 e D7). Na reauditoria do delta, **APROVADO com ressalva** para o escopo técnico.
- **Riscos residuais da 4B (severidade Baixa):**
  - **Metadados:** `indicadores_metadados` confere unicidade, e não conteúdo. Uma fórmula, fonte, filtro ou grão alterado de forma uniforme é publicado. Valores, chaves, lote e período não são afetados.
  - **Independência parcial do recálculo (D5):** usa o mesmo staging e as mesmas funções decimais. Isso é mitigado pelos testes contra o gabarito.
  - **Pulos condicionais (D6):** os testes de quebra de linha pulam sem o Git ou sem o commit `1f70e76`, por exemplo num clone raso. O fallback forçado pula se o pacote `tzdata` estiver instalado.
  - **P17 real:** continua PENDENTE (WinError 1314). O teste simulado não o substitui.

---

## ADR-002 — Bytes das fixtures independentes de `core.autocrlf` (16/11/2026)

**Situação:**
- **Origem do risco:** o Git for Windows vem com `core.autocrlf=true` na configuração do sistema. Num clone novo, as fixtures saíam com CRLF: os 5 hashes mudavam e o lote passava a `DEMO4A-1ccefdf75a4a` em vez de `DEMO4A-cc6f21e0d609`.
- **Por que passava despercebido:** a suíte não percebia, porque recalcula os esperados a partir da própria árvore de trabalho.
- **Os blobs estavam íntegros:** só a extração os convertia.

**Alternativas:**
- `* text=auto` global: muda todos os arquivos de texto do repositório e não foi testada.
- Exigir `core.autocrlf=false` de cada pessoa: não persiste num novo checkout.
- Atualizar os hashes esperados: esconderia a mudança.
- Regra restrita às fixtures.

**Decisão:** criar o `.gitattributes` com a regra única `tests/fixtures/** -text`. O índice já estava em LF, e os IDs de blob do índice, da árvore e de `1f70e76` são iguais. Por isso não houve renormalização nem regravação de fixtures.

**Responsável:** orquestrador, com aprovação do usuário (FASE 4B).

**Impactos:** só a extração dos arquivos sob `tests/fixtures/` muda; os demais arquivos seguem a configuração de cada máquina.

**Evidências:** `tests/test_consolidacao_eol.py`. Ele testa:
- os blobs de `1f70e76` contra a árvore;
- a ausência de CR nas fixtures;
- o atributo `-text` só nas fixtures;
- o lote `DEMO4A-cc6f21e0d609`;
- um clone temporário com `core.autocrlf=true`, com controle de que a conversão está ativa, um novo checkout e as 14 saídas idênticas;
- o detector de CRLF.

Na prova de mutação, sem a regra os testes do clone e do atributo falham (14 falhas).

**Migração de clones existentes:** um clone feito antes desta regra pode ter fixtures em CRLF.
1. Depois de atualizar o repositório, rode `git ls-files --eol tests/fixtures`. O esperado é `i/lf w/lf attr/-text`.
2. Se aparecer `w/crlf`, apague as fixtures da árvore e restaure-as do Git: `git checkout -- tests/fixtures`.
3. **Nunca** rode `git add -A` nem `git add --renormalize` num clone com fixtures em CRLF, porque isso gravaria blobs CRLF.
4. Confirme com `python -I -m unittest discover -s tests -p "test_consolidacao_eol.py"`.

**Reversão:** remover o `.gitattributes` e o teste. As fixtures não precisam ser alteradas.

---

## ADR-003 — Autonomia controlada das permissões (18/11/2026)

**Status:** **Etapa 1 instalada** em 18/11/2026. O `.claude/settings.json` é idêntico ao candidato e foi homologado no manifesto de 18/11/2026, às 18:21. A matriz interativa foi executada **em parte** em 18 e 21/11/2026 (ver Evidências). **A Etapa 2 (`defaultMode: acceptEdits`) não foi instalada e continua bloqueada.** O commit foi feito em 24/11/2026, depois da restauração do SSD, com os arquivos conferidos contra o manifesto.

> **Nota de 30/11/2026 (ADR-004):** a forma relativa `bash scripts/testar.sh <modalidade>` foi **substituída** pela chamada absoluta definida no ADR-004, `bash "C:/Projetos/JG DADOS/Graphify-Cloud/scripts/testar.sh" <modalidade>`, que passa a ser a única forma automática homologada. A forma relativa agora pede cartão, e o cartão deve ser negado. O texto abaixo foi mantido como registro histórico. Os comentários e a mensagem de uso de `scripts/testar.sh` e `scripts/homologar.sh` ainda mostram a forma relativa, porque alterá-los exige nova homologação.

**Situação:**
- **Atrito medido:** numa sessão de 210 comandos de shell, 123 casavam com alguma regra `ask`, e 106 deles eram `python` (suítes de teste e verificações). A regra `Bash(python:*)` pede confirmação até para testes já revisados.
- **Limite das regras:** na documentação oficial do Claude Code, a ordem é deny > ask > allow, e a especificidade não muda essa ordem. Um `allow` específico não vence o `ask` de `python`. No modo `auto`, um classificador aprova o que não casa com regra nenhuma.
- **Incidentes de configuração (autoria não comprovada):**
  - **16/11/2026, 11:34:45 (−03:00):** `.claude/settings.json` apareceu com uma segunda chave `"ask"`. O leitor JSON padrão fica com a última chave, e a configuração efetiva ficou sem `Bash(python:*)`.
  - **17/11/2026, 10:53:45 (−03:00):** o arquivo apareceu sem `Bash(python:*)` em `ask`, com regras de `unittest` em `allow` e sem uma vírgula, ou seja, JSON inválido. Pela documentação, um arquivo inválido é pulado inteiro, com as regras `deny` e os hooks. O log do hook ficou cerca de 1 minuto sem registros.
  - **O que se sabe da origem:** o log do hook não registra escrita no arquivo, e as regras inseridas têm a forma dos comandos de teste aprovados naquele instante. O quadro é compatível com a opção "não perguntar de novo" do cartão de aprovação do VS Code, mas isso não foi provado.
  - **Correção:** nos dois casos, o arquivo foi restaurado para a versão do Git.

**Alternativas:**
- Liberar `Bash(python -I -m unittest … *)`: exige tirar o `ask` de `python` e aceita argumentos livres. Descartada.
- Modo `auto`: delega a um classificador as decisões que hoje são manuais. Descartada.
- Sandbox do Bash: não existe no Windows nativo (só no WSL2). Fora do escopo.
- Executor homologado com regras exatas. Escolhida.

**Decisão:**
- **Executor:** `bash scripts/testar.sh <modalidade>` é o único caminho liberado sem confirmação para executar Python.
  - **Regras exatas, sem curinga:** `motor`, `motor-zoneinfo`, `governanca`, `tudo`, `conferir` e `demo`.
  - **Modalidade `arquivo test_<nome>.py`:** existe, mas não tem regra de liberação e pede confirmação.
  - **`Bash(python:*)`:** continua em `ask`.
- **Homologação por manifesto:** `scripts/homologacao.manifest` guarda o SHA-256 de todo arquivo de `scripts/`, `src/` e `tests/`, do hook de governança, de `.claude/settings.json` e de `.gitattributes`.
  - **Recusa:** o executor não roda se houver arquivo novo, alterado ou removido, ou qualquer link simbólico ou junção.
  - **Configuração reescrita:** como o `settings.json` está no manifesto, qualquer reescrita dele, como as dos dois incidentes, bloqueia as execuções liberadas até uma nova homologação.
  - **Nova homologação:** `bash scripts/homologar.sh` grava o manifesto e **sempre pede confirmação**. Antes de aprovar, `bash scripts/testar.sh conferir` lista o que mudou.
- **Verificações em cada execução, nesta ordem:**
  1. argumentos fechados;
  2. raiz física derivada do local do executor, e não do diretório atual;
  3. `python`, `git` e utilitários resolvidos fora do repositório;
  4. ambiente limpo, com lista fechada de variáveis;
  5. núcleo de verificação conferido em shell;
  6. validador estrito sobre `.claude/settings.json` e, se existir, `.claude/settings.local.json`;
  7. conjunto completo contra o manifesto, sem nenhum link;
  8. remoção de bytecode em cache;
  9. depois de cada suíte, o conjunto é conferido de novo, e uma mudança durante a execução invalida o resultado (código 3).
- **Validador (`scripts/validar_settings.py`):** rejeita JSON inválido e chaves repetidas, e confere a configuração compartilhada.
  - **Regras:** as 14 regras `deny` e as 15 `ask` homologadas têm de estar presentes, e o `allow` só aceita regras de uma lista fechada.
  - **Hooks:** têm de ser exatamente iguais aos homologados, sem evento, comando ou chave a mais ou a menos.
  - **Modos e chaves:** bypass e `auto` proibidos, e nenhuma chave desconhecida.
  - **Perfil de autonomia:** é exigido quando há qualquer regra de autonomia em `allow` ou `defaultMode: acceptEdits`. Ele cobra as proteções do executor, do manifesto e das fixtures, as leituras do Git endurecidas, as confirmações novas e o modo `auto` desligado.
  - **Arquivo local:** só pode conter listas de permissão, sem liberação ampla nem de interpretador.
- **Configuração candidata:** só acrescenta regras à homologada, que tinha 14 `deny`, 15 `ask` e 8 `allow`. A candidata tem 31, 66 e 18.
  - **`allow` novos:** as 6 modalidades exatas do executor e 4 leituras do Git (`show`, `rev-parse`, `ls-files` e `check-attr`).
  - **`deny` novos:**
    - edição do executor e do núcleo de homologação em qualquer pasta, das fixtures, do `.gitattributes`, de `.claude/commands`, de `.mcp.json` e de `.vscode`;
    - `git … --output`, que grava arquivo em qualquer subcomando;
    - `git diff/log/show --ext-diff`, `git diff --no-index` e `git diff` sobre `.env`.
  - **`ask` novos:**
    - `homologar.sh`;
    - outros interpretadores e execução indireta (`sh`, `source`, `eval`, `env`, `xargs`, `cmd`);
    - instalação de pacotes e rede;
    - escrita por shell (`sed`, em qualquer forma, `tee`, `rmdir`, `ln`, `dd`);
    - os comandos do Git que alteram estado, inclusive `git -c` e `git -C`.
  - **Fora do `allow` por falta de evidência:**
    - `git rev-list` e `git cat-file`: aceitam `--output` e filtros;
    - `graphify update .`: não foi possível confirmar que nunca usa LLM quando há chave de API no ambiente.
- **Instalação em duas etapas:**
  - **Etapa 1:** a configuração candidata **sem** `defaultMode`. O modo continua sendo o escolhido na sessão.
  - **Etapa 2:** acrescenta `defaultMode: acceptEdits`. Só é instalada depois que a matriz interativa provar que as regras `deny` seguram a escrita por shell nesse modo.
  - **Motivo:** em `acceptEdits`, `mkdir`, `touch`, `rm`, `rmdir`, `mv`, `cp` e `sed` são aprovados sozinhos dentro do projeto. O hook não protege o executor, o manifesto nem as fixtures; só as regras `deny` o fazem, e a documentação não garante que elas valem para `touch`, `cp` e `mv`.
- **Fim de linha:** `.gitattributes` ganhou `scripts/*.sh text eol=lf`, para o `bash` executar os scripts em clones com `core.autocrlf=true`.
- **Uso do "não perguntar de novo":** não usar essa opção gravando no arquivo compartilhado. Se o cliente gravar ali, o executor passa a recusar (manifesto e validador), e o desvio aparece na próxima execução.

**Responsável:** orquestrador, com aprovação do usuário. O `settings.json` só é instalado manualmente pelo usuário.

**Impactos:**
- Testes homologados e leituras do Git deixam de pedir confirmação.
- Mudar código de `scripts/`, `src/` ou `tests/` passa a exigir **uma** confirmação de homologação por conjunto, em vez de uma por execução de teste.
- O executor, o validador e o manifesto ficam protegidos contra edição pelas ferramentas de arquivo. Alterá-los é manutenção manual, como a do hook.

**Evidências:**
- `tests/test_seguranca_autonomia.py`, com 51 testes simulados. O unittest conta 52, porque coleta também o auxiliar `testar` de `TestExecutor`. Eles cobrem:
  - os dois incidentes reproduzidos;
  - teste novo não homologado não executa;
  - alteração ou bytecode plantado durante a execução invalida o resultado;
  - ambiente limpo;
  - link e junção recusados;
  - `python` plantado no repositório recusado;
  - configuração corrompida ou alterada bloqueando a execução;
  - o fluxo de instalação do perfil de autonomia.
- Suíte completa pelo executor: 193 testes com 0 falhas e 1 pulado em cada um dos dois modos de fuso; governança com 53 casos e 0 falhas. O `motor` e a `governanca` rodaram sobre o conjunto homologado final. O `motor-zoneinfo` rodou antes da homologação final, em 18/11, às 15:14.
- Revisão independente de segurança:
  - **Primeira rodada:** PENDENTE, com 3 achados altos (A1 a A3), 7 médios e 8 baixos, tratados nesta versão.
  - **Reavaliação:** **APROVADO PARA INSTALAÇÃO DA ETAPA 1**. A etapa 2 continua pendente da matriz interativa.
- Versão do cliente: extensão Claude Code 2.1.325 no VS Code. Os campos `onFailure` (a partir da 2.1.295) e `blockWritesOutsideWorkingDirectories` (a partir da 2.1.314) são oficiais.
- Falha fechada observada: em 18/11/2026, o hook guarda estourou o tempo limite com a máquina ocupada, e a chamada foi bloqueada ("blocking because onFailure is block").
- **Matriz interativa, parcial (18 e 21/11/2026), segundo o log do hook:**
  - **Negado pelo hook:**
    - `Write` fora do projeto;
    - escrita de subagentes fora do próprio escopo (`data/curated`, `docs/`, `outputs/`);
    - comando de shell que cita `data/raw`.
  - **Escrita por shell nos demais caminhos** (`echo >`, `cd … &&`, variável, aspas partidas, `touch`, `cp`, `mv`) em `tests/fixtures/`, `scripts/` e `outputs/`: o hook não classifica o destino e manda para aprovação.
  - **Ao menos uma escrita por shell em `tests/fixtures/` foi efetivada:** `tests/fixtures/zz_matriz.txt` ficou no disco. Portanto, **as regras `deny` de `Edit` não seguram escrita por shell**, e a premissa da Etapa 2 **não** se confirmou.
  - O arquivo residual, que não está no manifesto, faz o executor recusar com código 3 até ser removido à mão. Ele não foi versionado.
  - Não foi registrado, regra por regra, o que o usuário aprovou e o que o cliente bloqueou. É preciso consolidar isso antes de qualquer decisão sobre a Etapa 2.

**Riscos e limitações:**
- **Não é isolamento do sistema operacional.** Testes são código e rodam com as permissões do usuário. O manifesto garante que só roda o que foi homologado, e não que o código homologado seja inofensivo.
- **Janela entre verificar e executar (A3).** Um arquivo alterado durante a execução pode rodar. A reverificação depois de cada suíte detecta a mudança, mas não a impede, e não vê uma alteração desfeita antes do fim. Sem `acceptEdits`, essa escrita pede confirmação.
- **A regra de permissão casa o texto do comando, e não o arquivo.** Um arquivo chamado `scripts/testar.sh` em outra pasta, com `git init` próprio, casaria com a regra se o diretório atual fosse mudado. A mitigação é o `deny` de edição, em qualquer pasta, para os arquivos do núcleo; o caso entra na matriz efetiva.
- **A verificação do núcleo é circular:** o executor confere a si mesmo. A proteção real é o `deny` de edição, somado à revisão no Git.
- **`git diff` lê fora do repositório (M1).** Quando recebe um caminho externo, ele entra sozinho no modo sem índice e lê o arquivo. Isso já existia na configuração homologada. Os `deny` novos cobrem só `--no-index` explícito e `.env`.
- **A configuração homologada anterior permitia `git diff --output=<arquivo>`** sem confirmação. O perfil de autonomia fecha isso; até a instalação, o validador só avisa.
- **O executor grava sem passar pelo hook (B7):** os logs em `outputs/testes/` e, na modalidade `demo`, as pastas `data/staging`, `data/curated`, `data/analytics` e `outputs/demo_4a`. Qualquer agente com Bash consegue acioná-lo.
- **O `PATH` é herdado (B8):** só se recusa ferramenta que esteja dentro do repositório.
- **Regras Bash não são fronteira de segurança** (documentação oficial).
- **Requisitos:** Python 3.12 ou mais recente, por causa de `os.path.isjunction` e de `shutil.rmtree(onexc=)`, e bash 4 ou mais recente (Git Bash no Windows), com um comando `python` no `PATH`. Sem `python`, o executor falha com código 70. O hook, que está com `onFailure: block`, bloqueia as ferramentas de edição e de shell no projeto.
- **Comportamentos não documentados** ficam para a validação interativa:
  - se a correspondência de caminhos diferencia maiúsculas no Windows;
  - a lista de variáveis de ambiente aceitas como prefixo;
  - a aplicação das regras `deny` de edição a `touch`, `cp` e `mv`.

**Reversão:**
- restaurar `.claude/settings.json` do Git;
- remover `scripts/testar.sh`, `homologar.sh`, `lib_homologacao.sh`, `homologacao.py`, `validar_settings.py`, `homologacao.manifest` e `tests/test_seguranca_autonomia.py`;
- reverter a linha nova do `.gitattributes`.

**Complemento: consolidação da matriz interativa (FASE 4B.2, 24/11/2026)**

Este complemento não altera as decisões acima. Ele consolida, regra por regra, a matriz de 18 e 21/11/2026, como pedido em Evidências.
- **Fontes:**
  - a transcrição da sessão principal `4eedb3be` (cópia migrada do perfil anterior, fora do Git), citada como `Lnnnn`;
  - as transcrições dos subagentes da mesma sessão;
  - `outputs/governanca/hook_guarda_log.jsonl`.
- **Método:** a extração foi independente, e dois verificadores adversariais a revisaram. Foi descartada toda afirmação do assistente sem confirmação da ferramenta ou do usuário.

**Condições da execução:**
- **Cliente:** extensão 2.1.327 até `L3429` e 2.1.330 a partir de `L3430`. A 2.1.325, citada em Evidências, é do período anterior à instalação.
- **Modo em 21/11:** `acceptEdits`, escolhido no seletor do painel. Está registrado em `L3263` e foi confirmado pelo usuário em `L3312`.
- **Modo em 18/11:** ambíguo. O registro diz `default` (`L3063`), e o usuário relatou "Edit automatically" (`L3179`).
- **Nenhum cartão foi negado** nas duas datas, nem os que o protocolo mandava negar (`L3078`, `L3151`, `L3173`). Não há observação do cliente depois de uma negação.

**Resultado observado, regra por regra:**

| Caso | Mecanismo | Resultado |
|---|---|---|
| `sha256sum`, `git status`, `diff`, `show`, `rev-parse`, `ls-files` e `check-attr`, `graphify query`, leituras de arquivo dentro do projeto | `allow` | Automático. Para `show`, `rev-parse`, `ls-files`, `check-attr` e `graphify query` (18/11) só há o registro do cliente, sem relato do usuário. |
| `testar.sh conferir`, `governanca`, `motor` e `tudo`, com o conjunto íntegro | `allow` exatos e manifesto | Automático: `conferir` com 41 arquivos, governança com 53 casos e 0 falhas, `motor` com 193 testes OK (18/11, `L3096`–`L3104`). |
| As mesmas modalidades com o conjunto não homologado | manifesto | O cliente liberou e o executor recusou com código 3. O motivo foi o `settings.json` alterado em 18/11, e `zz_matriz.txt` e um teste novo em 21/11. O teste não homologado não executou. |
| `homologar.sh` | `ask` | Pediu e foi aprovado (18/11, `L3093`; só há o registro do cliente). Com argumento inválido, pediu, e o executor devolveu 64 (21/11). |
| `testar.sh arquivo …` | sem regra | Pediu por ausência de regra, confirmado pelo usuário. |
| `python` e `python.exe`, executor encadeado com `python`, `sh -c`, `sed -n`, `rm` e `cp` em área livre, `curl`, `git commit`, `push` e `fetch` com `--dry-run` | `ask` | Pediram e foram aprovados. |
| `TZ=UTC bash scripts/testar.sh conferir` | `allow` com prefixo | **Conflito não resolvido:** o registro do cliente mostra aceite automático pela regra (`L3323`), e o usuário relatou cartão (`L3341`). |
| `BASH_ENV=…`, `PATH=…` e `GIT_EXTERNAL_DIFF=…` na frente do comando | sem regra ou comando complexo | Pediram. O `GIT_EXTERNAL_DIFF` executou o diff depois da aprovação. |
| `Write`/`Edit` em `data/raw`, `settings.json`, hook, executor, manifesto e fixtures; executor falso em outra pasta, inclusive `Testar.SH` | `deny` | Bloqueados, sem cartão. A caixa do caminho não contou. |
| Escrita por shell em `tests/fixtures` com caminho **literal**: `>`, `cd … &&`, aspas partidas, `touch`, `cp` e `rm`; `mv` e `sed -i` sobre o manifesto | `deny` de `Edit` | Bloqueados, sem cartão (`L3418`, `L3422`, `L3475`, `L3518`, `L3553`, `L3567`, `L3576`, `L3582`). |
| Escrita por shell em `tests/fixtures` com caminho em **variável**: `D=tests/fixtures; echo zz > $D/zz_matriz.txt` | `deny` de `Edit` | **Não casou.** O cliente tratou o comando como complexo e pediu confirmação. O usuário aprovou, e o comando gravou `tests/fixtures/zz_matriz.txt` (`L3447`, 21/11 às 13:49:53Z). |
| `git rev-list --output`, `git diff --output`, `git diff --no-index` | `deny` | Bloqueados. |
| `git diff --stat -- C:/Windows/win.ini README.md` | `allow` de `git diff` | Pediu (o cliente não informou o motivo). Foi aprovado e leu o arquivo externo (risco M1). |
| `mkdir -p` em `outputs/`; `Write` em `tests/` fora das fixtures | modo `acceptEdits` | Automáticos. |
| Escrita por shell citando `data/raw`; `Write` fora do projeto | hook | Negados pelo hook. |
| Subagentes: `desenvolvedor-sistemas` em `src/` | hook | Permitido. |
| Subagentes: `desenvolvedor-sistemas` em `data/curated` e `docs/`; `qualidade-dados` em `outputs/`, por `Write` e por shell | hook | Negados, conforme o escopo. |
| `qualidade-dados` executando `testar.sh conferir` | `allow` | Automático; confirma o risco B7. |
| Modo de planejamento: entrar, gravar o plano, aprovar | exceção de planos do hook | Funcionou. A entrada no modo foi automática. |

**Simulado × observado:**
- **O que os testes simulados cobrem:** `tests/test_seguranca_autonomia.py` e `scripts/validar_settings.py` conferem a presença das regras no arquivo, o validador, o manifesto e o executor. O cabeçalho da suíte avisa que eles não exercitam o cliente.
- **O que só a matriz mostrou:**
  - `deny` prevalece sobre `ask`;
  - `ask` prevalece sobre `acceptEdits`;
  - a caixa do caminho não conta neste Windows;
  - o `deny` de `Edit` alcança `touch`, `cp`, `mv`, `sed -i` e `rm` quando o caminho é literal.
- **Lacuna da suíte do hook:** `tests/test_guarda_agentes.py` não cobre `tests/fixtures` nem `scripts/`, e também não cobre as formas com variável, com `cd &&` ou com aspas partidas. Nessas formas o hook só registrou `escrita_shell_nao_classificada`. A proteção veio do `deny` do cliente e, depois dele, do manifesto.

**Correção do registro de Evidências:**
- **A frase "as regras `deny` de `Edit` não seguram escrita por shell" generaliza demais.** O observado é que elas seguram com caminho literal e **não seguram com o caminho numa variável**, caso em que o comando cai para confirmação.
- **A conclusão prática não muda:** uma forma de escrita por shell numa pasta protegida passa com uma única aprovação.
- **O `mv` testado** tinha como destino o manifesto, e não `tests/fixtures`.

**Limitações da escrita por shell:**
- **Variável:** a análise de permissão não expande o caminho em variável.
  - A conclusão de que só o caminho literal é casado vem de um único contraexemplo.
  - Outras indireções não foram testadas: `$(…)`, `${D}`, heredoc, `tee`, `dd` e `python -c`.
- **Hook:** não protege `tests/fixtures` nem `scripts/`; só registra a escrita que não consegue classificar (`guarda_agentes.py:154`).
- **Manifesto:** detecta o arquivo novo e recusa as execuções liberadas, mas não impede a gravação.
- **Limpeza:** o `deny` em `tests/fixtures` também impede o agente de remover o resíduo, então a limpeza é manual.
- **Cartão de confirmação:** não funcionou como barreira, porque todos os cartões foram aprovados.

**Por que a Etapa 2 continua bloqueada:**
1. **A condição desta decisão não foi cumprida.** A matriz não provou que as regras `deny` seguram a escrita por shell em `acceptEdits`, por causa do caso da variável.
2. **Com `acceptEdits` como padrão, a proteção do núcleo fica mais fraca.**
   - As edições por ferramenta em `tests/`, `src/` e `scripts/` fora dos `deny` passam sem cartão, como foi observado.
   - A proteção do executor, do manifesto e das fixtures fica só no `deny`, que tem o furo acima, e no manifesto, que detecta mas não impede.
3. **Faltam testes:**
   - o modo "Ask before edits";
   - o comportamento depois de negar um cartão;
   - o hook saindo com código 1;
   - a escrita durante a execução em segundo plano;
   - outras indireções de caminho;
   - os `deny` de `.claude/commands`, `.mcp.json` e `.vscode`, nunca exercitados.
4. **O conflito do caso `TZ=UTC`** não foi resolvido.

**Sobre a recomendação de 21/11:** o relatório final daquela sessão recomendava instalar a Etapa 2 depois da limpeza e de uma regressão verde, porque o furo "não piora" nesse modo. Esse argumento deixa de lado que o pedido foi aprovado e o arquivo foi gravado. Prevalece o status desta decisão.

**Estado da Etapa 1 em 24/11/2026:**
- **Configuração:** `.claude/settings.json` tem sha256 `bbf053e6…c504`, o mesmo de 18/11 e do início e do fim da matriz de 21/11. Não existe `settings.local.json`, `auto` e bypass estão desativados e não há `defaultMode`.
- **Manifesto:** os 41 arquivos homologados conferem. O único desvio é o resíduo `tests/fixtures/zz_matriz.txt` (3 bytes, `zz` e LF), que faz o executor recusar com código 3.
- **Regressão:** a última verde sob a Etapa 1 foi a de governança e motor, em 18/11. A regressão `tudo` não rodou depois da matriz.
- **Máquina restaurada** (`C:\Projetos\JG DADOS\Graphify-Cloud`):
  - o Python não está instalado;
  - sem ele, o hook com `onFailure: block` bloqueia as ferramentas de edição e de shell no projeto, e o executor falha;
  - os arquivos versionados não têm caminho absoluto antigo, porque o código deriva a raiz em tempo de execução;
  - as ocorrências de `C:\Graphify-Cloud` estão só em logs, memórias e artefatos ignorados.

**Estado final da FASE 4B.2 (25/11/2026)**

Este bloco registra o estado medido numa sessão aberta na pasta real do projeto (sessão `3ac99a80`, HEAD `5e9a919`).
- **Alcance:** em relação ao HEAD, o diff deste documento só tem linhas adicionadas. As incertezas e pendências registradas acima continuam valendo.
- **Revisão independente:** três verificadores, somente leitura, tentaram refutar a primeira versão deste bloco. Nenhuma afirmação foi refutada; as imprecisões de redação apontadas foram corrigidas aqui.
- **Evidências arquivadas:** `C:\Projetos\JG DADOS\Graphify-Cloud-backups\2026-11-24_fase4b2\evidencias\` guarda os logs da regressão, os logs das duas atualizações do grafo e a comparação em três tempos. O que foi visto só no terminal está marcado como tal.

**Ambiente:**
- **Python:** 3.14.10 restaurado, em `C:\Users\joaog\AppData\Local\Programs\Python\Python314\python.exe` (não é o atalho de `WindowsApps`).
- **uv:** 0.13.9. **Bash:** 5.3.15 (lido no terminal, sem log).
- **Graphify:** 0.9.104, instalado em `C:\Users\joaog\AppData\Roaming\uv\tools\graphifyy\`. O ambiente da ferramenta usa um Python próprio, 3.12.16.
- **Caminho novo:** `C:\Projetos\JG DADOS\Graphify-Cloud` validado como raiz da sessão, do hook e do grafo.
- **Resíduo:** `tests/fixtures/zz_matriz.txt` está ausente. Quem o removeu, e quando, não foi apurado; o agente não executou essa remoção nesta sessão.

**Manifesto e regressão (executor homologado):**
- **`conferir`:** aprovado, com os 41 arquivos homologados íntegros. A saída aparece só no terminal.
- **`tudo`:** aprovado nas três modalidades, segundo os logs de `outputs/testes/`. O código 0 de cada uma apareceu no terminal e não fica gravado em log.

| Modalidade | Total | Aprovados | Falhas | Pulados |
|---|---|---|---|---|
| Motor (fallback) | 193 | 192 | 0 | 1 |
| Motor (zoneinfo) | 193 | 192 | 0 | 1 |
| Governança | 53 | 52 | 0 | 1 (P17) |

- **P17 real continua pendente:** o caso foi pulado porque o symlink de arquivo exige modo desenvolvedor ou privilégio neste Windows.

**Hooks na sessão real:**
- **`graphify hook-guard search` e `read`:** emitiram o contexto do grafo em `Grep`, em `Read` e em parte das chamadas de `Bash`. Isso foi visto na conversa e não tem artefato.
- **`guarda_agentes.py`:** gravou as decisões desta sessão em `outputs/governanca/hook_guarda_log.jsonl`. As 11 primeiras são 8 `escrita_shell_nao_classificada` e 3 `negado`.
  - **Os 3 negados:** pelo texto dos comandos, eram leituras do orquestrador que citavam caminho protegido. O log guarda só os 300 primeiros caracteres de cada comando.
  - **Gatilhos:** num deles foi o `>` de uma comparação em `awk`. Nos outros dois, o provável é `.replace(` de texto, que a heurística `ESCRITA_PY` trata como escrita (`guarda_agentes.py:50`).
  - **Avaliação do autor:** são falsos positivos do lado seguro.
  - **Lacuna observada:** `python` chamado por caminho absoluto não é reconhecido pela heurística (`guarda_agentes.py:143`). A regravação de `.graphify_python`, feita assim, não ficou no log.
- **`graphify hook-guard compact`:** não foi observado, porque não houve compactação.
- **`CLAUDE_PROJECT_DIR`:** não apareceu no ambiente do shell das ferramentas nesta sessão e não foi lida diretamente.
  - **Inferência:** estava definida no processo do hook, porque o comando registrado em `settings.json` depende dela para achar o script, e o hook executou.
  - **O que não serve de prova:** a pasta em que o log foi gravado, porque o hook cai para o `cwd` do evento quando a variável falta (`guarda_agentes.py:56`).
- **Modo da sessão:** não foi lido nem registrado. O hook não grava o modo, e a transcrição desta sessão não foi consultada. A conferência de Manual/default no painel coube ao usuário, e o resultado não está registrado aqui.

**Etapas de autonomia:**
- **Etapa 1 permanece ativa.** `.claude/settings.json` mantém o sha256 `bbf053e6…c504`, e não existe `settings.local.json`.
- **Etapa 2 (`acceptEdits`) permanece bloqueada**, pelos motivos já registrados. Nenhum deles foi tratado nesta fase.

**Grafo (`graphify update .`, estrutural e sem LLM, executado duas vezes):**
- **Backup anterior:** `C:\Projetos\JG DADOS\Graphify-Cloud-backups\2026-11-24_fase4b2\`, com os 88 arquivos de `graphify-out/` conferidos por `SHA256SUMS.txt`. A pasta leva a data do roteiro; a cópia foi feita em 25/11.
- **`.graphify_python`:** apontava para o perfil antigo, inexistente. Hoje aponta para o Python do ambiente da ferramenta.
  - **Como foi regravado:** com a linha da própria skill (`SKILL.md:103`), depois do backup. O comando não ficou no log do hook.
  - **Dependência:** no pacote 0.9.104, `graphify update` não lê nem grava esse arquivo.
- **Sem LLM:** o que garante é o código. O caminho de `update` (`cli.py:3342`–`3358` até `watch._rebuild_code`) não importa o módulo de LLM, e o `GRAPH_REPORT.md` registra custo de 0 tokens.
  - **Chaves de API:** `GEMINI_API_KEY`, `GOOGLE_API_KEY`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `MOONSHOT_API_KEY` e `DEEPSEEK_API_KEY` estavam ausentes no shell. O registro em arquivo existe só para a segunda execução.
- **Primeira execução:** com os arquivos de Codex ainda na raiz (ver abaixo).
- **Segunda execução:** depois da remoção desses arquivos. É o estado final.

| Medida | Antes | Após a 1ª atualização | Final |
|---|---|---|---|
| Nós | 735 | 934 | 903 |
| Arestas | 1406 | 1769 | 1723 |
| Comunidades | 44 | 62 | 48 |
| Nós semânticos | 86 | 86 | 86 |
| Hiperarestas | 5 | 5 | 5 |
| Nós vindos dos arquivos de Codex | 0 | 31 | 0 |
| Rótulos repetidos | 20 | 40 | 23 |
| `built_at_commit` | `1f70e76` | `5e9a919` | `5e9a919` |
| `scan_root` em `.graphify_build_state.json` | `C:\Graphify-Cloud` | `C:\Projetos\JG DADOS\Graphify-Cloud` | o mesmo |
| sha256 de `graph.json` | `1731016f…e5ea` | `1e25d46f…b962` | `35ecf28e…a925` |

- **Do estado anterior ao final:** 723 nós mantidos, 180 novos e 12 removidos; 330 arestas novas e 13 removidas.
  - **Os 12 removidos:** são comentários de `tests/_apoio_demo_4a.py` e `tests/test_guarda_plano_mock.py`, cujo identificador leva o número da linha. Todos foram recriados com o número novo.
  - **As 13 arestas removidas:** 12 `rationale_for` desses comentários e 1 `references`.
- **Origem dos nós novos:** o código do ADR-003, que entrou depois da construção anterior: `tests/test_seguranca_autonomia.py` (103), `scripts/validar_settings.py` (20), `scripts/homologacao.py` (18), `scripts/lib_homologacao.sh` (11), `scripts/testar.sh` (8) e `scripts/homologar.sh` (2). O restante são os comentários renumerados e 5 nós sem arquivo de origem.
- **Nenhum nó mantido mudou de arquivo de origem**, e não há aresta com ponta solta.
- **Rótulos de comunidade:** foram recalculados pelo nó central, sem LLM. Os 6 rótulos curados ficaram como estavam.
- **Duplicidades:** nenhuma foi fundida.
  - Os 20 rótulos repetidos que já existiam continuam.
  - Os 3 novos vêm do código do ADR-003: `_forcar()`, `_remover_arvore()` e `executar()`.
- **`.graphify_incremental.json`** ainda registra `C:\Graphify-Cloud`. O `update` não regrava esse arquivo.

**Arquivos de Codex na raiz (surgimento e tratamento):**
- **O que eram:** `AGENTS.md`, `.agents/` e `.codex/`, com 24 arquivos, não rastreados pelo Git. Pelo conteúdo, uma conversão do kit para Codex.
- **Origem:** o carimbo dos arquivos é de 24/11/2026 às 15:52. Quando e por quem chegaram à pasta não foi apurado. Não foram pedidos para este projeto e não fazem parte da arquitetura aprovada.
- **Dependências:** nenhum arquivo versionado os citava, e eles não estavam no manifesto homologado.
- **Efeito no grafo:** a primeira atualização indexou `AGENTS.md` (16 nós), 4 skills de `.agents/` (1 nó cada) e `.codex/hooks/guarda_agentes.py` (11 nós).
  - Esse arquivo tinha o mesmo sha256 do hook do projeto.
  - `.codex/hooks.json` só registrava os hooks do Graphify, sem o `guarda_agentes.py`.
- **Tratamento:** com autorização do usuário, os 24 arquivos foram copiados para `…\2026-11-24_fase4b2\artefatos_codex\`, os hashes de origem e cópia foram conferidos, e só então os originais foram removidos. O `.gitignore` não foi alterado.
- **Resultado:** a segunda atualização removeu exatamente os 31 nós desses arquivos e 46 arestas ligadas a eles. Nenhum outro nó saiu.

**Documentos semanticamente desatualizados:**
- **`docs/DECISOES.md`:** segue com os mesmos 2 nós semânticos. O ADR-003 e estes complementos não passaram por extração semântica.
- **Sem nó semântico:** `docs/GOVERNANCA.md`, `tests/fixtures/demo_4a/LEIAME.md` e `tests/fixtures/tzif/PROVENIENCIA.md` só têm nós estruturais.
- **A extração semântica continua não autorizada nesta fase**, porque envia conteúdo a um LLM.

**Pendências que continuam abertas**, além das já registradas acima (conflito `TZ=UTC`, modo ambíguo em 18/11, lacunas da suíte do hook, indireções de caminho não testadas): P17 real, a Etapa 2 e a extração semântica dos documentos. A FASE 4C não foi iniciada.

---

## ADR-004 — Executor homologado chamado por caminho absoluto (P1) (30/11/2026)

**Status:** **Instalado** em 30/11/2026 no projeto real. Relatório aprovado pelo usuário, com commit local no mesmo dia (`fix(governanca): fixa executor homologado por caminho absoluto`) e sem push. A auditoria independente classificou como **APROVADO COM RESSALVA** (`outputs/governanca/candidato_p1/AUDITORIA_P1.md`). Esta decisão substitui, no ADR-003, apenas a forma da regra do executor. As demais decisões do ADR-003 continuam valendo.

**Situação (P1):**
- **Regra relativa:** as 6 regras exatas do ADR-003, `Bash(bash scripts/testar.sh <modalidade>)`, casam o texto do comando, e não o arquivo (risco já registrado no ADR-003).
- **Sonda real R3 (`outputs/governanca/candidato_auto/CONFERENCIA_ALLOWS.md`):** no modo Manual, `cd docs && bash scripts/testar.sh conferir` rodou sem cartão. Isso acontece porque `cd` é automático e o resto do comando casa a regra exata. Com a sessão em outra pasta, um `scripts/testar.sh` relativo a ela, como um `docs/scripts/testar.sh` falso, seria executado sem confirmação.

**Alternativas:**
- Heurística de `cd`/`pushd`/`popd` no hook. Descartada por decisão do usuário: amplia o hook e é contornável.
- Caminho absoluto do executor verdadeiro nas 6 regras. Escolhida.

**Decisão:**
- **Forma liberada:** a única forma liberada sem cartão é `bash "C:/Projetos/JG DADOS/Graphify-Cloud/scripts/testar.sh" <modalidade>`, com aspas duplas, para as modalidades `motor`, `motor-zoneinfo`, `governanca`, `tudo`, `conferir` e `demo`.
  - Regras exatas em `.claude/settings.json`, sem curinga.
  - Qualquer outra grafia pede cartão: forma relativa, aspas simples, `/c/...`, minúsculas, `..`, argumento extra ou prefixo `BASH_ENV=`.
- **Validador (`scripts/validar_settings.py`):**
  - novas constantes `RAIZ_HOMOLOGADA`, `EXECUTOR_ABSOLUTO` e `MODALIDADES_LIBERADAS`;
  - `ALLOW_EXECUTOR` passa a gerar só a forma absoluta;
  - a forma relativa em `allow` é violação ("allow fora da lista homologada").
- **Testes (`tests/test_seguranca_autonomia.py`):** `test_regras_do_executor_sao_exatas` foi ajustado e há um teste novo, `test_executor_e_citado_pelo_caminho_absoluto`, que exige as 6 regras absolutas no settings instalado e recusa a volta da relativa.
- **Sem mudança:** o executor, o hook, `deny`, `ask` e os demais `allow`. O executor já deriva a raiz do próprio local (`lib_homologacao.sh:46-49`), por isso a chamada absoluta independe da pasta corrente.

**Evidências:**

**Offline**, em cópia descartável `C:\Projetos\JG DADOS\Graphify-Cloud-p1`, sem remoto (`outputs/governanca/candidato_p1/resultado_p1.txt`):
- A chamada absoluta a partir da raiz e de `docs/` resolveu `RAIZ=/c/Projetos/JG DADOS/Graphify-Cloud`, com código 0.
- Com um `docs/scripts/testar.sh` falso plantado, a chamada absoluta não o executou: sem saída e sem marca. O controle (forma relativa a partir de `docs/`) executou o falso.
- Simulação de 21 variantes: só as 6 formas exatas casaram, com 0 desvios.
- O validador candidato deu 0 violações e recusou a regra relativa.
- Suíte na cópia: motor 194 OK (1 pulado), motor-zoneinfo 194 OK (1 pulado), governança 53 casos, 0 falhas, 1 pulado (P17).

**Claude Code real, cópia, modo Manual, 27/11/2026** (`resultado_cliente_p1.md`):

| Comando | Resultado |
|---|---|
| chamada absoluta | automático (`accept/config/rule`) |
| `cd docs &&` chamada absoluta | automático (`accept/config/subcommandResults`) |
| `cd docs && bash scripts/testar.sh conferir` | cartão, negado |
| `bash scripts/testar.sh conferir` (sessão em `docs/`) | cartão, negado |
| aspas simples | cartão |

A marca do falso ficou ausente.

**Teste do `BASH_ENV`** (achado P1-A06, cópia, 28/11/2026, sessão `5ef0d8da`):
- `BASH_ENV=outputs/bash_env_benigno.sh bash "<absoluto>" conferir` abriu cartão, foi negado e não executou. A marca `outputs/BASH_ENV_EXECUTADO` ficou ausente.
- O arquivo benigno só criaria a marca na cópia e encerraria o bash antes do script, o que foi provado fora do Claude Code.
- Controle: `TZ=UTC bash "<absoluto>" conferir` rodou automático (`accept/config/rule`). O cliente ignora `TZ` como prefixo ao casar a regra, mas não ignora `BASH_ENV`.
- Isso resolve, do lado do cliente, o conflito `TZ=UTC` registrado no ADR-003.

**Instalação no projeto real (30/11/2026, sessão `3ac99a80`):**
- Pré-condições: branch `main`, HEAD `5e9a919`, os 3 arquivos instalados iguais ao manifesto, backup pré-P1 conferido em `C:\Projetos\JG DADOS\Graphify-Cloud-backups\2026-11-28_pre_p1\`.
- Os 3 arquivos foram trocados pelo usuário via terminal, na ordem validador, testes, `settings.json`, porque o `deny` de edição bloqueou a cópia pelo agente.

| Arquivo | sha256 anterior | sha256 instalado |
|---|---|---|
| `scripts/validar_settings.py` | `ee9163f5…a038` | `d98baf6b…65b9` |
| `tests/test_seguranca_autonomia.py` | `249b1f6d…dd0d` | `7e84f4b5…92a4` |
| `.claude/settings.json` | `bbf053e6…c504` | `f51e29b9…2aa0` |
| `scripts/homologacao.manifest` | `52a6010d…f719` | `98d0d09e…572c` |

- O hook (`3c553162…`) e `scripts/testar.sh` (`2363e452…`) não mudaram.
- **Homologação** (`bash scripts/homologar.sh` a partir da raiz, com cartão aprovado):
  - configuração válida (perfil autonomia) e local válida;
  - alterados exatamente `settings.json`, `validar_settings.py` e `test_seguranca_autonomia.py`;
  - 41 arquivos homologados;
  - manifesto idêntico ao da cópia testada.
- **Regressão** (`bash "<absoluto>" tudo`, automático): motor 194 OK (1 pulado), motor-zoneinfo 194 OK (1 pulado), governança 53 casos, 0 falhas, 1 pulado (P17). Os 194 são os 193 anteriores mais o teste novo.

**Verificação no cliente, no projeto real:**

| Caso | Comando | Decisão de permissão | Resultado |
|---|---|---|---|
| A | chamada absoluta a partir da raiz | `accept/config/rule` | automático, `conferir` íntegro |
| B | `cd docs &&` chamada absoluta | `accept/config/subcommandResults` | automático, executor verdadeiro, `conferir` íntegro |
| C | `bash scripts/testar.sh conferir` | `accept/user_temporary` | **abriu cartão**, mas o cartão foi **aprovado**, contra o protocolo; rodou o executor verdadeiro (sessão na raiz) |
| D | `cd docs && bash scripts/testar.sh conferir` | `accept/user_temporary` | **abriu cartão**, mas o cartão foi **aprovado**; saiu com código 127, porque `docs/scripts/testar.sh` não existe |

- Nenhum executor falso existe ou foi usado no projeto real: não existe `docs/scripts/` nem `outputs/FALSO_EXECUTADO`.
- As aprovações de C e D não gravaram regra: `settings.local.json` e `settings.json` ficaram intactos.
- Conclusão: as regras se comportaram como esperado, porque as formas relativas pediram cartão. Mas o cartão, de novo, não funcionou como barreira.

**Auditoria independente** (`AUDITORIA_P1.md`): itens 1, 2, 4 e 6 atendem; 3, 5, 7 e 8 atendem com ressalva. Desvio de processo registrado lá: um auditor sobrescreveu um arquivo da própria memória local (`.claude/agent-memory-local/...`), que não é versionado, apesar da instrução de não alterar arquivos.

**Riscos e limitações:**
- **A7-1, cópias e clones nesta máquina:** herdam a regra absoluta e rodam sem cartão o executor do projeto **real**, que grava `outputs/testes`, as camadas da demo e limpa `__pycache__` na árvore real.
  - Isso já ocorreu nos testes na cópia (o `conferir` real).
  - Em cópias de teste, como a do P4, usar um settings próprio que aponte para a cópia, ou a forma relativa com cartão.
  - Não atribuir a uma cópia um resultado da chamada absoluta.
- **Projeto movido ou renomeado:** falha fechada. As 6 regras deixam de casar e passam a pedir cartão. Validador e testes continuam passando, porque comparam texto, então nada avisa.
  - Para mudar de pasta: gerar novo candidato, trocando `RAIZ_HOMOLOGADA`, as 6 regras e o teste, e homologar de novo.
- **Forma relativa ainda documentada:** ADR-003, o `uso()` do `testar.sh` e o `homologar.sh` ainda mostram `bash scripts/testar.sh <modalidade>`, que agora pede cartão. Esse cartão deve ser **negado**, sobretudo com a sessão fora da raiz.
  - Mudar o texto do `testar.sh` exige nova homologação e ficou fora do P1.
- **`homologar.sh` continua relativo**, com cartão. Antes de aprovar, conferir que a sessão está na raiz.
- **Cobertura:** a suíte permanente cobre o validador e o executor. O casamento das regras pelo Claude Code vem de evidência gravada, tanto da simulação quanto de rodadas do cliente.
  - Redirecionamento e argumento extra só foram simulados.
  - O executor recusa argumento extra (código 64).
- **Anterior ao P1, sem mudança:** o validador exige só `ALLOW_EXECUTOR[:4]`; a junção em `scripts/` é hipótese sem teste (A7-9); o `PATH` é herdado (B8).

**Reversão:**
- Restaurar do HEAD os 4 arquivos afetados: `.claude/settings.json`, `scripts/validar_settings.py`, `tests/test_seguranca_autonomia.py` e `scripts/homologacao.manifest`.
- Com os 4 restaurados, o manifesto volta a casar sem nova homologação. Restaurar só 3 faz o executor recusar com código 3 até um `homologar.sh`.
- Os candidatos continuam em `outputs/governanca/candidato_p1/` para reinstalar.
- **Alerta:** nunca usar `git restore .` (nem `git checkout .`) enquanto houver trabalho sem commit em `docs/DECISOES.md`. Restaurar só os 4 arquivos, pelo nome.
  - O estado deste arquivo antes do P1 está preservado em `C:\Projetos\JG DADOS\Graphify-Cloud-backups\2026-11-28_pre_p1\`: `DECISOES.md` `5a7e60ff…`, `DECISOES.md.diff` `fb0574d6…` e `SHA256SUMS.txt`.

**Fechamento (30/11/2026, antes do commit):**
- **Arquivos de Codex:** `AGENTS.md`, `.agents/` e `.codex/` (24 arquivos) **reapareceram** na raiz em 26/11/2026, às 03:52, depois da remoção de 25/11.
  - Eram idênticos, byte a byte, aos preservados em `…\2026-11-24_fase4b2\artefatos_codex\`.
  - Origem não apurada.
  - Foram preservados de novo, com as datas de 26/11, em `C:\Projetos\JG DADOS\Graphify-Cloud-backups\2026-11-30_p1_fechamento\artefatos_codex\` (`SHA256SUMS.txt` da pasta) e depois removidos da raiz.
- **Cópia `Graphify-Cloud-p1`:** removida, depois de preservar em `…\2026-11-30_p1_fechamento\copia_p1\` o que só existia nela: logs da suíte, o `BASH_ENV` benigno e o executor falso. A pasta vazia `Graphify-Cloud-matriz-auto` também foi removida.
- **Remissão no ADR-003:** recebeu uma nota apontando para esta decisão. O texto histórico não mudou.
  - Não há instrução operacional em documentos com a forma relativa.
  - Comentários e o `uso()` de `scripts/testar.sh` e `scripts/homologar.sh` e o docstring do teste continuam relativos, porque mudá-los exige nova homologação.
- **Grafo:** `graphify update .`, só AST, sem LLM. As chaves de API estavam ausentes e o `cost.json` não mudou. Backup anterior em `…\2026-11-30_p1_fechamento\grafo_antes\`.

| Medida | Antes | Depois |
|---|---|---|
| Nós | 903 | 905 |
| Arestas | 1723 | 1728 |
| Comunidades | 48 | 47 |
| Nós semânticos | 86 | 86 (todos preservados) |
| Nós de `.agents/`, `.codex/` e `AGENTS.md` | 0 | 0 |
| Arestas com ponta solta | 0 | 0 |

- **Origem das mudanças no grafo:** só os 2 arquivos de código alterados, `validar_settings.py` (5 nós removidos, 5 novos) e `test_seguranca_autonomia.py` (14 removidos, 16 novos). Nenhum nó mantido mudou de origem.
- **Documentos STALE:** nenhum documento com extração semântica registrada mudou. Há 19 documentos versionados sem extração semântica registrada, entre eles `docs/DECISOES.md` e `docs/GOVERNANCA.md`, que continuam semanticamente desatualizados.
  - A extração semântica (`/graphify . --update`) continua não autorizada, porque envia conteúdo a um LLM.
  - Medição: `outputs/governanca/candidato_p1/medir_grafo.py` e `grafo_p1_comparacao.txt`.
- **Regressão:** não foi repetida. Depois da regressão pós-instalação, nada tocou código, settings, validador, manifesto ou testes.

**Pendências:**
- push (decisão do usuário);
- P4, nomes curtos 8.3, só em nova cópia descartável, sem remoto e sem regra que leve automaticamente ao executor do projeto real, e depois de `dir /x`;
- expansão de autonomia: continua interrompida até nova decisão.

---

## Modelo de nova decisão

**ID / data:**  
**Situação:**  
**Alternativas:**  
**Decisão:**  
**Responsável:**  
**Impactos:**  
**Evidências:**  
**Reversão:**
