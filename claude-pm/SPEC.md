# claude-pm: especificação para o Claude Code

> **Como usar:** na raiz do repositório `dotfiles`, rode:
>
> ```bash
> claude "Leia claude-pm/SPEC.md e implemente o claude-pm, fase por fase. Ao fim de cada fase, rode os testes e só avance quando passarem."
> ```

## 0. Regras gerais

- **Escopo:** o `claude-pm` é uma ferramenta pessoal que faz parte deste
  repositório de dotfiles. **Não** é publicado: sem npm, Homebrew,
  instalador `curl | sh`, GitHub Actions, releases, `LICENSE`, `CHANGELOG` ou
  controle de versão próprio. Já existem alternativas publicadas; esta é só a
  minha.
- **Idioma:** mensagens do CLI, ajuda, comentários e README em **português**,
  como os scripts de `setup/`. Nomes de funções e variáveis em inglês. Os
  nomes dos subcomandos continuam em inglês (`add`, `list`, `use`...).
- **Zero dependências em tempo de execução:** um único script bash, sem jq
  nem python.
- **Plataforma:** só Linux. macOS, WSL e Windows não são suportados nem
  testados.
- Não invente recursos fora desta especificação. Se algo estiver ambíguo,
  escolha a opção mais simples e diga qual foi no resumo final.
- Não faça commit nem push.

## 1. O que o projeto faz

O Claude Code guarda configuração **e login** em `~/.claude`, a menos que a
variável `CLAUDE_CONFIG_DIR` aponte para outro diretório. Esse é o jeito
documentado de manter várias contas logadas:
https://code.claude.com/docs/en/authentication#log-in-with-multiple-accounts

O `claude-pm` dá a cada conta o seu próprio diretório de configuração e
inicia o `claude` com `CLAUDE_CONFIG_DIR` apontando para ele. Resultado:

- cada conta tem login, histórico, settings, MCP e plugins próprios;
- várias contas podem rodar **ao mesmo tempo** em terminais diferentes;
- o `claude-pm` **nunca lê, copia ou move tokens**: só define variáveis de
  ambiente.

Fatos verificados com o Claude Code 2.1.x (não "corrija" isto):

- Com `CLAUDE_CONFIG_DIR` definido, o Claude Code grava `.claude.json`
  **dentro** desse diretório. Sem a variável, usa `~/.claude.json`.
- O e-mail logado fica em `.claude.json` → `oauthAccount.emailAddress`, e a
  organização em `oauthAccount.organizationName`.
- No Linux, a credencial vai para `<config-dir>/.credentials.json`.
- Existem os subcomandos `claude auth login`, `claude auth logout` e
  `claude auth status --text`.
- `CLAUDE_CODE_OAUTH_TOKEN`, `ANTHROPIC_AUTH_TOKEN` e `ANTHROPIC_API_KEY` no
  ambiente **têm prioridade** sobre o login da conta.
- Logins "keyless" do Claude Console ficam fora do diretório de
  configuração, então não são separados por conta. Documente isso; não tente
  resolver.

## 2. Arquivos

Dentro do `dotfiles`:

```
claude-pm/claude-pm      # o CLI (bash, executável)
claude-pm/test/run.sh    # testes do CLI (sem dependências)
claude-pm/README.md      # documentação de uso (português)
claude-pm/SPEC.md        # este arquivo
```

Integração com o resto do repositório:

- `setup/hardware.sh`: nova linha na lista `LINKS`,
  `claude-pm/claude-pm` → `.local/bin/claude-pm`. O `~/.local/bin` já está
  no `PATH` pelo `.zshrc`, e a função `link` já cria a pasta de cima quando
  falta.
- `.zshrc`: carrega o autocompletar depois do `source $ZSH/oh-my-zsh.sh`
  (que roda o `compinit`), só se o comando existir:
  `command -v claude-pm > /dev/null && eval "$(claude-pm completion zsh)"`.
- `CLAUDE.md` da raiz, seção `## Test suites`: nova linha para a suíte
  `claude-pm` (seção 8).
- `setup/README.md`, tabela "Links das configs": nova linha
  `~/.local/bin/claude-pm` ← `claude-pm/claude-pm`.

## 3. Armazenamento

- Diretório de dados: `$CLAUDE_PM_HOME`, padrão `~/.claude-pm` (modo 700).
- Contas: `$CLAUDE_PM_HOME/accounts/<nome>/` (modo 700). Cada uma é um
  diretório de configuração completo do Claude Code.
- Conta adotada (`adopt`): `accounts/<nome>` é um **symlink** para o
  diretório existente. O caminho passado ao Claude Code é o **alvo real** do
  symlink, nunca o caminho do link.
- Conta padrão: arquivo `$CLAUDE_PM_HOME/default` com o nome numa linha.
- Conta `main`: é o `~/.claude` original. Sempre existe, nunca é alterada,
  e é usada **sem** `CLAUDE_CONFIG_DIR` (faça `unset`).
- Vínculo de pasta: arquivo `.claude-account` com o nome da conta numa linha.
  Ao ler, remova espaços e `\r` nas pontas.
- **Caminhos canônicos:** normalize `$CLAUDE_PM_HOME` uma vez, no início,
  com `realpath -m` (resolve symlinks e aceita um diretório que ainda não
  existe). No `adopt`, grave como alvo do symlink o caminho canônico do
  diretório (`realpath -e`). Assim o `CLAUDE_CONFIG_DIR` é igual em toda
  execução e a detecção de diretório já adotado compara caminhos iguais.

**Nomes de conta:** regex `^[a-z0-9][a-z0-9_-]{0,39}$`. São reservados
`main` e todos os nomes de subcomando, incluindo os aliases.

## 4. Comandos

| Comando                            | Comportamento |
| ---------------------------------- | ------------- |
| `claude-pm` (sem argumentos)       | Igual a `run` sem nome. |
| `claude-pm <conta> [args...]`      | Atalho para `run <conta> [args...]`. Só vale se a conta existir. |
| `run [nome] [-- args...]`          | Resolve a conta (seção 5), avisa sobre variáveis de credencial, mostra `[claude-pm] conta: X` no stderr **só se for TTY**, exporta o ambiente e faz `exec claude args...`. Um primeiro argumento começando com `-` é repassado ao claude, não tratado como nome. |
| `add <nome> [--share]`             | Cria `accounts/<nome>` com modo 700. Com `--share`, executa o mesmo que `share`. Termina sugerindo `claude-pm login <nome>`. |
| `adopt <nome> <dir>`               | Registra um diretório existente como conta (symlink para o caminho canônico, seção 3). Recusa: diretório inexistente, `~/.claude`, algo dentro de `$CLAUDE_PM_HOME`, diretório já adotado por outra conta (comparando caminhos canônicos), nome reservado ou já usado. |
| `login [nome] [args]`              | `exec claude auth login args` com a conta. |
| `logout [nome] [args]`             | `exec claude auth logout args` com a conta. |
| `status [nome] [args]`             | `exec claude auth status --text args` com a conta. |
| `list` / `ls`                      | Tabela `CONTA / LOGIN / DIRETÓRIO`. LOGIN mostra `email (org)` ou `(sem login)`. Caminhos sob `$HOME` aparecem como `~/...`; contas adotadas recebem ` (adotada)`. Marcadores: `*` = padrão; `>` = conta que seria usada nesta pasta. Rodapé explica os marcadores e a origem da escolha. |
| `use <nome>`                       | Grava a conta padrão. |
| `pin <nome>` / `unpin`             | Cria ou remove `.claude-account` na pasta atual. |
| `which` / `current [nome]`         | Mostra a conta resolvida, o login, a origem da escolha e o diretório. |
| `env <nome>`                       | Imprime código de shell (sh, bash e zsh) que troca o terminal atual: `export CLAUDE_CONFIG_DIR=…` + `export CLAUDE_PM_ACCOUNT=…`. Para `main`, usa `unset CLAUDE_CONFIG_DIR`. Os valores vão sempre entre **aspas simples escapadas** (`'` vira `'\''`); **não** use `printf %q`, que pode gerar `$'...'`, inválido no sh POSIX. Se o stdout for TTY, avisa que é para usar com `eval`. |
| `env --reset`                      | Imprime o código que desfaz o `env`. |
| `exec <nome> [--] <cmd...>`        | Exporta o ambiente da conta e faz `exec cmd...`. O nome é obrigatório. |
| `share <nome>`                     | Cria symlinks de `~/.claude` para a conta, só para itens que existem na origem e ainda não existem no destino: `CLAUDE.md settings.json keybindings.json agents commands skills output-styles hooks templates`. Os links apontam para `$HOME/.claude/<item>` (que neste dotfiles já são links para o repo), então editar o repo vale para todas as contas. **Não** compartilhe `plugins` (o diretório guarda caminhos absolutos). Recusa `main` (código 2) e contas adotadas (código 1: os links seriam gravados no diretório original). A origem é sempre `$HOME/.claude`, mesmo com `CLAUDE_CONFIG_DIR` definido. |
| `remove` / `rm <nome> [-y\|--yes]` | Recusa `main`. Conta adotada: remove só o symlink e avisa que o diretório foi mantido. Conta normal: pede confirmação `[s/N]` (lida do stdin; só `s` ou `S` confirma; EOF conta como `N`), roda `claude auth logout` com a conta (ignorando falha, com aviso) e apaga o diretório com `rm -rf -- "${ACCOUNTS_DIR:?}/$name"`. Se era a conta padrão, apaga `default` e avisa. |
| `doctor`                           | Lista: claude no PATH (com `claude --version`), diretório de dados, avisos sobre variáveis de credencial e sobre `CLAUDE_CONFIG_DIR` definido fora do claude-pm (definido com `CLAUDE_PM_ACCOUNT` vazio), cada conta (`ok`/`FALHA` se o diretório adotado sumiu) e a conta resolvida aqui. Sai com código 1 se houver FALHA. |
| `completion zsh`                   | Imprime o script de autocompletar do zsh (seção 7). Outro shell → código 2. |
| `__accounts`                       | Oculto: imprime `main` e as contas, uma por linha. Usado pelo autocompletar. |
| `help`, `-h`, `--help`             | Ajuda completa, com exemplos e a ordem de escolha da conta. |

**Códigos de saída:** 0 = ok; 1 = erro de execução (conta inexistente
passada a um subcomando, como `run wrok` ou `use wrok`; claude ausente…);
2 = erro de uso (argumento inválido, comando desconhecido).

**Segurança contra erro de digitação:** `claude-pm wrok` com conta
inexistente **nunca** pode cair em outra conta. Como não é subcomando nem
conta, é um comando desconhecido: sai com código 2 sem chamar o claude.

**Leitura dos argumentos** (vale para o atalho, `run`, `login`, `logout` e
`status`):

- O primeiro argumento é o nome da conta, a menos que comece com `-`. Nesse
  caso não há nome (a conta é resolvida pela seção 5) e todos os argumentos
  são repassados.
- Um `--` logo depois do nome (ou na primeira posição) é removido; tudo o
  que vem depois é repassado sem interpretação. O `--` é opcional:
  `run work --continue` e `run work -- --continue` são iguais.
- No nível de cima, `claude-pm -h` e `--help` são do claude-pm. Qualquer
  outro primeiro argumento começando com `-` (por exemplo
  `claude-pm --continue`) é tratado como `run` sem nome e repassado ao
  claude.

## 5. Como a conta é escolhida

Quando nenhum nome é passado, vale a primeira regra que bater:

1. `.claude-account` na pasta atual ou em qualquer pasta acima, subindo até
   `/`. Conteúdo com formato inválido (fora da regex) gera um aviso e o
   arquivo é ignorado.
2. `CLAUDE_PM_ACCOUNT` no ambiente (definida por `env`). Formato inválido:
   aviso e a variável é ignorada.
3. A conta padrão (`use`), se o arquivo existir. Formato inválido: aviso e
   o arquivo é ignorado.
4. `main`.

**Conta inexistente nunca cai para a próxima regra.** Se o pin,
`CLAUDE_PM_ACCOUNT` ou a conta padrão tiverem um nome válido de uma conta
que não existe (por exemplo, removida depois), o comando sai com código 1,
dizendo de onde veio o nome (o arquivo `.claude-account` com caminho, a
variável ou `default`), e não chama o claude. Seguir em frente iniciaria o
claude na conta errada sem o usuário perceber. `list`, `which` e `doctor`
não saem por isso: mostram o problema na linha da origem.

Ao iniciar qualquer processo, exporte `CLAUDE_PM_ACCOUNT=<nome>` e
`CLAUDE_CONFIG_DIR=<dir>` (ou `unset` para `main`).

## 6. Regras de implementação do bash

- Shebang `#!/usr/bin/env bash` e `set -euo pipefail`. Pode usar recursos
  do bash moderno (arrays associativos, `mapfile`, `${var,,}`).
- Cuidado com `set -e`: não termine funções com `[ cond ] && cmd`, porque
  isso retorna 1 quando a condição é falsa. Use `if` ou `return 0` no final.
- Cores só quando o fd correspondente for TTY, `NO_COLOR` estiver vazio e
  `TERM` for diferente de `dumb`. Erros e avisos vão para o stderr.
- Leia o JSON com `grep -o` + `sed`, sem jq ou python. Aceite espaços em
  volta do `:`. Com `pipefail`, um `grep` sem resultado derruba o script:
  use `|| true` nessas leituras.
- `list`, `which` e `doctor` leem o login do `.claude.json` da conta
  (`~/.claude.json` para `main`) e **não** chamam `claude auth status`, que
  sai com código 1 quando não há login. Só o subcomando `status` chama o
  `claude auth status`, via `exec`.
- Sempre use aspas: os testes usam um HOME com espaço no caminho.
- Passe no `shellcheck -S warning` sem `disable` que não esteja justificado
  num comentário.

## 7. Autocompletar (zsh)

- Função `_claude-pm` com `_describe`, registrada com
  `compdef _claude-pm claude-pm`.
- Completa subcomandos e contas na 1ª posição, contas depois de subcomandos
  que recebem conta, diretórios no 3º argumento de `adopt` e `zsh` depois de
  `completion`. As contas vêm de `claude-pm __accounts`.
- Gere o script com heredoc de delimitador entre aspas (`<<'EOF'`).
- É carregado pelo `.zshrc` via `eval` (seção 2), depois do `compinit` do
  oh-my-zsh.

## 8. Testes

### `claude-pm/test/run.sh` (bash puro, sem bats)

- Cria um `claude` falso em `#!/bin/sh` que imprime
  `CONFIG=<CLAUDE_CONFIG_DIR ou <unset>> ACCOUNT=<CLAUDE_PM_ACCOUNT> ARGS=<args>`,
  responde `--version` com `9.9.9 (Claude Code)` e registra num log cada
  `auth logout`, junto com o `CLAUDE_CONFIG_DIR` usado.
- `HOME` temporário **com espaço no nome**, criado com `mktemp -d` e apagado
  no fim (`trap`). `PATH="<mock>:/usr/bin:/bin"`, para nunca chamar o
  `claude` real. `NO_COLOR=1`. Limpe todas as variáveis de credencial e as
  do claude-pm a cada reset.
- Cubra no mínimo:
  - `help`;
  - sem argumentos → `main`;
  - `add` (permissão 700, nomes inválidos, com maiúscula e reservados → código 2, duplicado → código 1);
  - `--share` cria links só do que existe, e `share` repetido não faz nada;
  - `share main` → código 2 e `share` em conta adotada → código 1, sem criar links;
  - atalho com argumentos;
  - `run -- "prompt com espaço"`;
  - `--continue` repassado, tanto em `run work --continue` quanto em `claude-pm --continue`;
  - erro de digitação não chama o claude (`claude-pm wrok` → código 2; `run wrok` → código 1);
  - pin, `CLAUDE_PM_ACCOUNT` e padrão apontando para conta inexistente → código 1, sem chamar o claude;
  - `use` e o marcador `*`;
  - `pin` em subpasta, `which` mostrando a origem, `list` com `>`, `unpin`;
  - `.claude-account` inválido gera aviso;
  - precedência entre pin, `CLAUDE_PM_ACCOUNT` e padrão;
  - `env` + `eval` (incluindo `main` e `--reset`);
  - `env` com `CLAUDE_PM_HOME` contendo espaço e aspas simples, avaliado de verdade com `sh -c 'eval ...'` e com `zsh -c 'eval ...'` (se o zsh existir);
  - `exec`;
  - `login`/`status`/`logout` chegam como `auth …`;
  - avisos de `ANTHROPIC_API_KEY` e `CLAUDE_CODE_OAUTH_TOKEN`;
  - `list` com e-mail e org;
  - `adopt` usa o caminho canônico (inclusive quando o diretório é alcançado por um symlink), recusa um diretório já adotado, e `remove` preserva o diretório;
  - `CLAUDE_PM_HOME` alcançado por um symlink: o `CLAUDE_CONFIG_DIR` repassado é o caminho canônico;
  - `remove` (`n` = cancela, `s` = apaga e faz logout no diretório certo, reseta a padrão; EOF = cancela);
  - `__accounts`;
  - `completion zsh` passa no `zsh -n` (se o zsh existir); `completion bash` → código 2;
  - `doctor` ok e com conta adotada quebrada → código 1;
  - claude ausente → código 1 (mas `add` funciona);
  - `CLAUDE_PM_HOME`;
  - comando desconhecido → código 2.
- Zere o log do mock antes de cada teste que depende dele. Imprima
  `N passed, M failed` e saia com código diferente de zero se houver falha.
- Linha a acrescentar na tabela `## Test suites` do `CLAUDE.md` da raiz:

  | Suite | Service | Type | Command | Gate |
  |---|---|---|---|---|
  | claude-pm | claude-pm | integration | `bash claude-pm/test/run.sh` | task |

## 9. Documentação

- **`claude-pm/README.md`** (português), no estilo dos outros README do
  repositório:
  - o que é e por que existe (uma frase);
  - instalação: o link criado pelo `setup/hardware.sh` e o autocompletar no
    `.zshrc`;
  - início rápido (`add`, `login`, `list`, rodar);
  - tabela de comandos;
  - "Qual conta é usada" (seção 5);
  - pin, `env` e `exec` (`claude-pm exec work -- code .`);
  - compartilhamento (o que é compartilhado e o que não é);
  - `adopt`;
  - "Como funciona", com o link da documentação oficial;
  - "Limitações": variáveis de credencial vencem, Console keyless não é
    separado, só Linux, use apenas contas suas;
  - testes (`bash claude-pm/test/run.sh`).
- **`setup/README.md`** e **`CLAUDE.md`**: as linhas da seção 2.

## 10. Fases de execução

1. **CLI:** `claude-pm/claude-pm` completo, executável.
2. **Testes:** `claude-pm/test/run.sh`. Rode e corrija até tudo passar.
3. **Integração:** linha no `LINKS` do `setup/hardware.sh` e a linha do
   autocompletar no `.zshrc`.
4. **Documentação:** `claude-pm/README.md`, `setup/README.md` e a linha da
   suíte no `CLAUDE.md`.
5. **Verificação final:**
   - `bash claude-pm/test/run.sh`;
   - `shellcheck -S warning claude-pm/claude-pm claude-pm/test/run.sh`;
   - `sh -n setup/hardware.sh` e `zsh -n .zshrc`;
   - se o `claude` real estiver instalado, crie uma conta temporária com
     `CLAUDE_PM_HOME` num diretório temporário, rode `claude-pm status
     <conta>` e confirme que aparece "Not logged in" sem tocar no
     `~/.claude`; apague o diretório temporário depois.
6. Não rode o `setup/hardware.sh` (ele mexe no sistema). Ao terminar, mostre
   um resumo e o que eu devo fazer à mão: rodar o passo dos links (ou criar
   o link `~/.local/bin/claude-pm`) e abrir um novo terminal.

## 11. Critérios de aceite

- [ ] `bash claude-pm/test/run.sh` passa.
- [ ] `shellcheck -S warning` passa no CLI e nos testes.
- [ ] `claude-pm wrok` (conta inexistente) sai com código 2 sem executar o claude.
- [ ] Pin, `CLAUDE_PM_ACCOUNT` ou padrão apontando para conta inexistente saem com código 1 sem executar o claude.
- [ ] O caminho passado em `CLAUDE_CONFIG_DIR` é sempre o canônico, igual em toda execução.
- [ ] `main` nunca recebe `CLAUDE_CONFIG_DIR`, e `~/.claude` nunca é alterado.
- [ ] Contas adotadas usam o caminho real, e `remove` não apaga o diretório delas.
- [ ] `setup/hardware.sh` cria o link `~/.local/bin/claude-pm` pela lista `LINKS`.
- [ ] Nenhum arquivo de publicação (npm, Homebrew, instalador, workflows, `LICENSE`, `CHANGELOG`) existe em `claude-pm/`.

## 12. Pré-requisitos e limitações conhecidas

Fatos conferidos em 2026-12-10 com o Claude Code 2.1.345 no Linux:

- `CLAUDE_CONFIG_DIR` cria o `.claude.json` dentro do diretório e não toca
  no `~/.claude.json`.
- `claude auth status --text` sem login imprime
  `Not logged in. Run claude auth login to authenticate.` e sai com código 1.
  Existe também `--json` (campos `loggedIn`, `configDirectory` etc.).

Ambiente local:

- Disponíveis: bash 5.3, zsh (com oh-my-zsh), shellcheck, coreutils
  (`realpath`) e o `claude` real.
- Ausente: `fish` (não é suportado).
