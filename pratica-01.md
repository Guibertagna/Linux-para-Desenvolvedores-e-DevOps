# Prática 01: Estrutura de Servidor Web

Etapa 1 da prática da disciplina **Linux para Desenvolvedores Web** (Módulo 1: Terminal e Sistema de Arquivos). Todos os comandos foram executados em `~/app-producao`, no Ubuntu 24.04.

## Aulas do módulo

| Aula | O que foi praticado |
|---|---|
| Primeiros comandos e produtividade | `whoami`, `hostname`, `uname -s` / `uname -a`, `date` com formatos (`+"%Y-%m-%d"`, `--iso-8601`), autocompletar com `Tab`, `Ctrl + C`, `Ctrl + L` e `history 5` |
| Navegação no sistema de arquivos | `pwd`, `ls`, `ls -la`, `ls -lah`, `cd` com caminho absoluto e relativo, `cd ..`, `cd ~` e `cd -` |
| Manipulação de arquivos e pastas | `mkdir -p`, `touch`, `cp`, `mv`, `rm`, `find -name` e `find -type f` |

## Preparação

O pacote base vem do repositório da disciplina. Baixei e descompactei na pasta pessoal:

```bash
curl -fsSL -o app-producao.zip https://github.com/pos-web-utfpr/linux/raw/HEAD/app-producao.zip
unzip app-producao.zip -d ~
cd ~/app-producao
```

## Atividade 1: Navegação, inspeção e deploy atômico

```text
$ ls -la
total 32
drwxrwxr-x  7 bert bert 4096 out  8 19:53 .
drwxr-x--- 67 bert bert 4096 dez  6 16:58 ..
drwxrwxr-x  3 bert bert 4096 out  8 19:52 backend
drwxrwxr-x  2 bert bert 4096 out  8 19:51 config
drwxrwxr-x  4 bert bert 4096 out  8 19:50 frontend
drwxrwxr-x  2 bert bert 4096 out  8 19:52 logs
-rw-r--r--  1 bert bert 1172 out  8 19:53 README.md
drwxrwxr-x  2 bert bert 4096 out  8 19:52 scripts
-rw-rw-r--  1 bert bert    0 out  8 19:52 temp_build.tmp

$ ls -l backend/
total 4
drwxrwxr-x 2 bert bert 4096 out  8 19:51 api
-rw-rw-r-- 1 bert bert    0 out  8 19:52 temp_debug.tmp

$ ls -la backend/
total 16
drwxrwxr-x 3 bert bert 4096 out  8 19:52 .
drwxrwxr-x 7 bert bert 4096 out  8 19:53 ..
drwxrwxr-x 2 bert bert 4096 out  8 19:51 api
-rw-r--r-- 1 bert bert  164 out  8 19:51 .env
-rw-rw-r-- 1 bert bert    0 out  8 19:52 temp_debug.tmp

$ ln -s backend/api current-api

$ ls -l current-api
lrwxrwxrwx 1 bert bert 11 dez  6 17:01 current-api -> backend/api

$ ls current-api/
server.js
```

O `ls -la backend/` não fazia parte da sequência pedida; rodei para comparar com o `ls -l backend/`.

### Diferença entre `ls` e `ls -la`

O `ls` sozinho mostra só os nomes, em colunas, e esconde tudo que começa com ponto. O `-l` muda para o formato longo: uma linha por item, com tipo e permissões (`d` para pasta, `-` para arquivo comum, `l` para link), número de links, dono, grupo, tamanho em bytes, data de modificação e nome. O `-a` inclui os itens ocultos.

No Linux, arquivo oculto não é um atributo especial, é só uma convenção: o nome começa com `.`. A flag `-a` tornou visíveis as entradas `.` (a própria pasta) e `..` (a pasta pai) e os chamados dotfiles, que normalmente são arquivos de configuração: `.env`, `.gitignore`, `.gitkeep`, a pasta `.git`.

Na raiz do pacote só apareceram `.` e `..`, mas a comparação dentro de `backend/` mostra o ponto importante: o `ls -l backend/` não lista o `.env`, que é justamente o arquivo com as credenciais do banco. Quem confia só no `ls` não enxerga o arquivo mais sensível do projeto.

### O que o `ln -s` fez e por que usar `current-api`

O `ln -s backend/api current-api` criou um link simbólico: um arquivo especial (tipo `l`) cujo conteúdo é apenas o caminho `backend/api`. Por isso o tamanho é 11 bytes, a quantidade de caracteres de `backend/api`. Nada foi copiado: `ls current-api/` lista o `server.js` da pasta real. As permissões `rwxrwxrwx` do link não importam, porque o acesso é verificado no destino.

Em deploy, cada versão da aplicação fica em uma pasta própria (`releases/v1`, `releases/v2`...) e o servidor web e o gerenciador de processos sempre usam um caminho fixo, como `current-api`. Para publicar uma versão nova:

1. a versão nova é copiada e preparada (dependências, build) na pasta dela, sem tocar na que está no ar;
2. o link é trocado para a pasta nova em uma única operação;
3. se algo der errado, o rollback é apontar o link de volta para a versão anterior, que continua intacta.

A troca é atômica quando é feita com um `rename()` do sistema de arquivos: quem acessa o caminho enxerga a versão antiga ou a nova, nunca uma cópia pela metade. É isso que permite publicar sem janela de indisponibilidade (zero downtime). A forma segura é criar um link temporário e renomeá-lo por cima do atual:

```bash
ln -s releases/v2 current-api.tmp
mv -T current-api.tmp current-api
```

O `ln -sfn` também troca o link, mas apaga o antigo antes de criar o novo, o que deixa um instante sem link. O processo da aplicação ainda precisa de um reload gracioso para carregar o código novo, mas os arquivos nunca ficam em estado inconsistente.

## Atividade 2: Limpeza de resíduos e governança

### 1. Localizar e remover os arquivos `.tmp`

```text
$ find . -type f -name "*.tmp"
./temp_build.tmp
./logs/cache_antigo.tmp
./backend/temp_debug.tmp

$ find . -type f -name "*.tmp" -print -delete
./temp_build.tmp
./logs/cache_antigo.tmp
./backend/temp_debug.tmp

$ find . -name "*.tmp" | wc -l
0
```

Raciocínio:

- Os arquivos estavam em subpastas, então `rm *.tmp` não resolveria: o curinga do shell só olha a pasta atual. O `find` percorre a árvore inteira.
- Primeiro rodei só a busca, sem apagar nada, para conferir a lista. Vieram exatamente os três arquivos do cenário.
- Depois repeti a mesma expressão com `-print -delete`, que apaga e mostra cada arquivo removido.
- `-type f` garante que só arquivos comuns sejam apagados (nunca uma pasta que termine em `.tmp`). As aspas em `"*.tmp"` impedem o shell de expandir o curinga antes de o `find` receber o padrão.
- A ordem importa: o `find` avalia a expressão da esquerda para a direita, então o `-delete` fica por último. `find . -delete -name "*.tmp"` apagaria o projeto inteiro.
- A contagem final 0 confirma a limpeza.

### 2. Inicializar `backend/.env` a partir do modelo

```text
$ diff config/env.template backend/.env
3c3
< DATABASE_URL=postgres://usuario:senha@localhost:5432/appdb
---
> DATABASE_URL=postgres://appuser:segredo123@localhost:5432/appdb
5a6
> MAX_REQUEST_LIMIT=50

$ cp config/env.template backend/.env

$ cat backend/.env
PORT=3000
NODE_ENV=production
DATABASE_URL=postgres://usuario:senha@localhost:5432/appdb
LOG_LEVEL=info
CORS_ORIGIN=http://localhost:5173
```

O `ls -la backend/` da atividade 1 mostrou que o pacote já trazia um `backend/.env`. Antes de sobrescrever, comparei com `diff` para saber o que seria perdido: outra senha de banco e a linha `MAX_REQUEST_LIMIT=50`. Como a missão é inicializar a configuração ativa a partir do modelo oficial, sobrescrevi com `cp`. Se a intenção fosse preservar uma configuração existente, o caminho seria `cp -n` (não sobrescreve) ou fazer um backup antes.

### 3. `.gitignore`

```text
$ cat .gitignore
# Arquivos temporarios de build/debug
*.tmp

# Logs de execucao (a pasta logs/ continua versionada pelo .gitkeep)
logs/*.log

# Credenciais do ambiente ativo
backend/.env
```

- `*.tmp`: padrão sem barra vale em qualquer nível do projeto, então cobre os `.tmp` da raiz e das subpastas, inclusive os que aparecerem no futuro.
- `logs/*.log`: com barra, o padrão é relativo à raiz do repositório e pega só os `.log` dentro de `logs/`. O `logs/.gitkeep` continua versionado, então a pasta existe em qualquer clone (o Git não versiona pasta vazia).
- `backend/.env`: credenciais nunca vão para o repositório. O que fica versionado é o `config/env.template`, com valores de exemplo.

O `.gitignore` só vale para arquivos que ainda não foram versionados. Se o `.env` já tivesse entrado em um commit, seria preciso tirá-lo do índice com `git rm --cached backend/.env` e trocar a senha, que continuaria no histórico.

## Atividade 3: Filtros de tempo e tamanho no `find`

```text
$ date
dom 06 dez 2026 17:01:43 -03

$ ls -l --time-style=long-iso logs/
total 8
-rw-r--r-- 1 bert bert 2222 2026-10-08 19:51 access.log
-rw-r--r-- 1 bert bert  460 2026-10-08 19:51 error.log

$ find logs/ -type f -mtime -7

$ find logs/ -type f -mtime +7
logs/.gitkeep
logs/error.log
logs/access.log

$ find logs/ -type f -size +10M

$ find logs/ -type f -mtime -7 -size +10M
```

**Arquivos modificados nos últimos 7 dias em `logs/`:**

```bash
find logs/ -type f -mtime -7
```

Aqui a busca voltou vazia, e o resultado está correto: o `unzip` preserva a data original dos arquivos (8 de outubro) e o comando foi executado em 6 de dezembro.

**`-mtime -7` × `-mtime +7`:** o `-mtime` conta quantos períodos de 24 horas se passaram desde a última modificação do conteúdo, descartando a fração.

- `-mtime -7`: menos de 7 períodos, ou seja, modificado nos últimos 7 dias.
- `-mtime +7`: mais de 7 períodos completos. Como a fração é descartada, na prática o arquivo precisa ter sido modificado há pelo menos 8 dias.
- `-mtime 7` (sem sinal): exatamente 7 períodos. Um arquivo modificado há 7 dias e meio não aparece nem no `-7` nem no `+7`.

O primeiro serve para achar o que mudou recentemente (investigação de incidente); o segundo, para achar o que é antigo (limpeza e rotação de logs).

**Arquivos com mais de 10 MB:** `-size +10M`, em que `+` significa "maior que" e `M` é mebibyte (1024 × 1024 bytes). Os testes do `find` são combinados com E lógico, então basta juntar os dois:

```bash
find logs/ -type f -mtime -7 -size +10M
```

Também voltou vazio, porque os logs do pacote têm poucos KB. Para ver o tamanho do que for encontrado, dá para acrescentar `-exec ls -lh {} +`. Um cuidado com o `-size`: o `find` arredonda o tamanho para cima na unidade pedida, então `-size -1M` só encontra arquivos vazios. Para limites pequenos é melhor usar `k` ou `c` (bytes).

## Atividade 4: Experimentação com IA (`file` × `stat`)

```text
$ file backend/api/server.js
backend/api/server.js: JavaScript source, ASCII text

$ stat backend/api/server.js
  Arquivo: backend/api/server.js
    Tamanho: 989       	Blocos: 8          bloco de E/S: 4096   arquivo comum
Dispositivo: 8,2	Inode: 10012715    Ligações: 1
Acesso: (0644/-rw-r--r--)  Uid: ( 1000/    bert)   Gid: ( 1000/    bert)
Acesso: 2026-12-06 16:58:37.744140639 -0300
Modificação: 2026-10-08 19:51:17.000000000 -0300
  Alteração: 2026-12-06 16:58:37.734370667 -0300
    Criação: 2026-12-06 16:58:37.734347262 -0300

$ file backend/.env scripts/harness-runner.sh frontend/public/index.html
backend/.env:               ASCII text
scripts/harness-runner.sh:  Bourne-Again shell script, ASCII text executable
frontend/public/index.html: HTML document, ASCII text

$ cp scripts/harness-runner.sh sem-extensao && file sem-extensao && rm sem-extensao
sem-extensao: Bourne-Again shell script, ASCII text executable
```

Resumo do que aprendi com a explicação e com o teste:

- O `stat` lê os metadados do inode: tamanho, blocos, número do inode, quantidade de links, permissões (em octal e simbólico), dono, grupo e as datas de acesso, de modificação do conteúdo (mtime), de alteração do inode (ctime) e de criação. Ele não abre o conteúdo.
- O `file` lê o conteúdo e ignora a extensão. Primeiro verifica se é pasta, link ou arquivo vazio. Depois compara os primeiros bytes com as assinaturas (*magic numbers*) da base da libmagic: JPEG começa com `FF D8 FF`, PNG com `89 50 4E 47`, ZIP com `PK`, binário ELF com `7F 45 4C 46`. Por fim, se for texto, identifica a codificação (ASCII, UTF-8) e procura pistas como a linha `#!` (shebang) e palavras típicas de cada linguagem.

O teste confirmou isso: o `server.js` foi reconhecido como JavaScript pelo conteúdo, e a cópia do script sem extensão continuou sendo identificada como script Bash por causa da linha `#!/usr/bin/env bash`. O "executable" na saída vem do shebang, não da permissão `x`.

O `stat` também mostrou uma diferença útil para auditoria: a data de modificação é 8 de outubro (o `unzip` restaurou a data original), mas as datas de alteração e de criação são do momento em que descompactei. A mtime pode ser definida por ferramentas como `unzip` e `touch`; a ctime é atualizada pelo kernel e não pode ser escolhida dessa forma.
