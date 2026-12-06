# Prática 02: Permissões e Auditoria de Logs

Etapa 2 da prática da disciplina **Linux para Desenvolvedores Web** (Módulo 2: Permissões, Logs e Editores). Continuação do ambiente `~/app-producao` da Etapa 1, no Ubuntu 24.04.

## Aulas do módulo

| Aula | O que foi praticado |
|---|---|
| Permissões de arquivos e sudo | Diagnóstico do `Permission denied` com `cat` e `ls -l` em um arquivo com `chmod 000` e correção com `chmod 644` (arquivo) e `chmod 755` (pasta) |
| Filtros e análise de logs com grep | `cat`, `grep "500"`, `grep -i`, pipe (`\|`), `wc -l` e redirecionamento com `>` e `>>` |
| Edição de arquivos com nano e vim | nano (`Ctrl + O`, `Enter`, `Ctrl + X`) e vim (`i`, `Esc`, `:wq`, `:q!`) em um arquivo `.env` |

## Atividade 1: Hardening de permissões

```text
$ chmod 755 config logs backend frontend

$ chmod 644 backend/api/server.js config/env.template

$ chmod 600 backend/.env

$ ls -ld backend
drwxr-xr-x 3 bert bert 4096 dez  6 17:01 backend

$ ls -l backend/.env
-rw------- 1 bert bert 138 dez  6 17:01 backend/.env

$ stat -c "%a %A %n" config logs backend frontend backend/api/server.js config/env.template backend/.env
755 drwxr-xr-x config
755 drwxr-xr-x logs
755 drwxr-xr-x backend
755 drwxr-xr-x frontend
644 -rw-r--r-- backend/api/server.js
644 -rw-r--r-- config/env.template
600 -rw------- backend/.env
```

O `stat` no final não fazia parte da sequência; usei para conferir todas as permissões de uma vez, em octal e em formato simbólico.

### O que significa a máscara 600

Cada dígito octal é a soma de leitura (`r` = 4), escrita (`w` = 2) e execução (`x` = 1), e os três dígitos valem, nesta ordem, para o dono, o grupo e os outros usuários.

| Dígito | Para quem | Soma | Permissão |
|---|---|---|---|
| 6 | dono | 4 + 2 | `rw-`: lê e escreve |
| 0 | grupo | 0 | `---`: nenhum acesso |
| 0 | outros | 0 | `---`: nenhum acesso |

Por isso o `ls -l` mostra `-rw-------`: só o dono lê e altera o arquivo, e ninguém executa. Para comparação, o 755 das pastas dá `rwx` ao dono e `r-x` aos demais (em pasta, `x` é a permissão de entrar e atravessar, e `r` a de listar), e o 644 dos arquivos de código dá `rw-` ao dono e só leitura aos demais.

### Por que o `.env` exige 600

O `.env` guarda os segredos da aplicação: senha do banco, chaves de API, tokens. Em um servidor real existem outros usuários e outros processos: contas de sistema, outras aplicações, o usuário do servidor web, ferramentas de backup e de coleta de logs. Com 644, qualquer um deles consegue ler o arquivo. Basta uma falha em outro serviço (uma leitura arbitrária de arquivo, por exemplo) para a senha do banco vazar. Com 600, só o dono, que deve ser o usuário que roda a aplicação, e o root conseguem ler.

O pacote original trazia o `.env` com `-rw-r--r--` (644), como apareceu no `ls -la backend/` da Etapa 1. Em um servidor com mais de um usuário, isso já seria um vazamento.

### Por que `chmod 777` é uma falha crítica

777 dá leitura, escrita e execução para todo mundo. Em uma pasta de aplicação web, isso significa que qualquer usuário ou processo da máquina, incluindo um serviço comprometido, pode:

- criar arquivos novos, como um script malicioso em uma pasta servida pelo servidor web, que depois é executado pelo navegador (execução remota de código);
- alterar o código existente, por exemplo injetando JavaScript malicioso nas páginas entregues aos usuários ou um backdoor na API;
- apagar ou substituir configurações e logs, inclusive para esconder um ataque.

O 777 costuma aparecer como "solução rápida" para um `Permission denied`, mas ele resolve o erro removendo toda a proteção. A correção certa é ajustar o dono e o grupo com `chown` e conceder só o mínimo necessário (princípio do menor privilégio).

## Atividade 2: Edição de configurações no terminal

Passos e atalhos usados no nano:

1. `nano backend/.env` abre o arquivo com o cursor no início da primeira linha (`PORT=3000`).
2. `Ctrl + E` leva o cursor para o fim da linha. Apaguei o `3000` com `Backspace` (4 vezes) e digitei `8080`.
3. `Alt + /` leva para a última linha do arquivo, a linha vazia depois de `CORS_ORIGIN`. Ali digitei `MAX_REQUEST_LIMIT=100`.
4. `Ctrl + O` salva. O nano pergunta o nome do arquivo (`backend/.env`) e o `Enter` confirma.
5. `Ctrl + X` fecha o editor.

Validação:

```text
$ cat backend/.env
PORT=8080
NODE_ENV=production
DATABASE_URL=postgres://usuario:senha@localhost:5432/appdb
LOG_LEVEL=info
CORS_ORIGIN=http://localhost:5173
MAX_REQUEST_LIMIT=100

$ ls -l backend/.env
-rw------- 1 bert bert 160 dez  6 17:04 backend/.env
```

A permissão continuou 600 depois da edição, porque o nano grava o conteúdo novo no mesmo arquivo em vez de criar outro. No vim o equivalente seria: `vim backend/.env`, `i` para entrar no modo de inserção, editar, `Esc` para sair dele e `:wq` + `Enter` para salvar e sair (ou `:q!` para sair sem salvar).

## Atividade 3: Mineração forense de logs

Antes de montar os filtros, olhei o formato das linhas:

```text
$ head -n 3 logs/access.log
192.168.1.10 - - [10/Out/2026:14:00:01] "GET /api/v1/status HTTP/1.1" 200 128
192.168.1.15 - - [10/Out/2026:14:00:05] "POST /api/v1/login HTTP/1.1" 401 64
10.0.0.45 - - [10/Out/2026:14:00:10] "GET /admin/config HTTP/1.1" 403 210
```

Separando por espaços, como o `awk` faz por padrão: `$1` é o IP, `$4` a data e hora, `$5` o método (com a aspa), `$6` o caminho, `$8` o código HTTP e `$9` o tamanho da resposta. Diferente do formato padrão do Apache, este log não tem o fuso horário entre colchetes, então o status fica no campo 8, não no 9. Conferir isso antes evita contar a coluna errada.

### 1. Ataque de força bruta no login

```text
$ grep '/api/v1/login' logs/access.log | awk '$8 == 401 {print $1}' | sort | uniq -c | sort -rn
     10 192.168.1.15
      3 10.0.0.99

$ grep '/api/v1/login' logs/access.log | awk '$8 == 401 {print $1}' | sort | uniq -c | sort -rn | head -n 1
     10 192.168.1.15
```

**Resposta:** o IP **192.168.1.15** fez **10 tentativas** de login com erro 401.

| Bloco | Função |
|---|---|
| `grep '/api/v1/login' logs/access.log` | mantém só as linhas do endpoint de login |
| `awk '$8 == 401 {print $1}'` | dessas, mantém as que têm status exatamente 401 e imprime só o IP. Comparar o campo, e não procurar "401" na linha inteira, evita falso positivo com o número no tamanho da resposta ou no caminho |
| `sort` | ordena os IPs para que os iguais fiquem lado a lado, porque o `uniq` só junta linhas repetidas consecutivas |
| `uniq -c` | junta as repetições e escreve a quantidade na frente de cada IP |
| `sort -rn` | ordena pela quantidade, numericamente (`-n`) e do maior para o menor (`-r`) |
| `head -n 1` | fica só com o primeiro, o IP com mais tentativas |

### 2. Falhas críticas (HTTP 500)

```text
$ awk '$8 == 500' logs/access.log | wc -l
4

$ grep -c '" 500 ' logs/access.log
4
```

**Resposta:** **4 requisições** receberam HTTP 500.

O `awk` sem bloco de ação imprime as linhas em que a condição é verdadeira (status igual a 500), e o `wc -l` conta as linhas. A versão com `grep -c` também funciona porque o padrão inclui a aspa que fecha a requisição e os espaços ao redor, então só casa com a coluna do status. Um `grep -c 500` puro poderia contar linhas que tivessem 500 no tamanho da resposta ou no caminho.

### 3. Relatório de IPs com erros 4xx ou 5xx

```text
$ awk '$8 ~ /^[45][0-9][0-9]$/ {print $1}' logs/access.log | sort | uniq -c | sort -k1,1nr -k2,2 > logs/relatorio-incidentes.txt

$ cat logs/relatorio-incidentes.txt
     10 192.168.1.15
      4 10.0.0.45
      4 172.16.0.8
      3 10.0.0.99
```

| Bloco | Função |
|---|---|
| `awk '$8 ~ /^[45][0-9][0-9]$/ {print $1}'` | a expressão regular aceita qualquer status de três dígitos que comece com 4 ou 5 (todos os 4xx e 5xx) e imprime o IP |
| `sort \| uniq -c` | agrupa e conta os erros de cada IP |
| `sort -k1,1nr -k2,2` | ordena pela contagem, do maior para o menor, e desempata pelo IP. Assim a ordem fica sempre a mesma (10.0.0.45 e 172.16.0.8 têm 4 erros cada) |
| `> logs/relatorio-incidentes.txt` | grava a saída no arquivo, sobrescrevendo o conteúdo anterior (`>>` acrescentaria no fim) |

O arquivo é `.txt`, então não cai na regra `logs/*.log` do `.gitignore` e fica versionado como resultado da análise.

### Extensão do incidente

Fui além das três perguntas para entender o que cada IP fez:

```text
$ grep '192.168.1.15' logs/access.log | tail -n 2
192.168.1.15 - - [10/Out/2026:14:10:05] "POST /api/v1/login HTTP/1.1" 401 64
192.168.1.15 - - [10/Out/2026:14:11:00] "POST /api/v1/login HTTP/1.1" 200 1024

$ awk '$1 == "10.0.0.45" {print $8, $6}' logs/access.log
403 /admin/config
404 /admin/db_dump
404 /wp-admin
404 /.env

$ awk '$8 == 500 {print $4, $1, $6}' logs/access.log
[10/Out/2026:14:03:15] 172.16.0.8 /api/v1/checkout
[10/Out/2026:14:05:01] 172.16.0.8 /api/v1/checkout
[10/Out/2026:14:07:50] 172.16.0.8 /api/v1/checkout
[10/Out/2026:14:10:30] 172.16.0.8 /api/v1/checkout

$ cat logs/error.log
[2026-10-10 14:03:15] [error] [pid 1042] [client 172.16.0.8] Conexao com banco de dados falhou: connection timeout
[2026-10-10 14:05:01] [error] [pid 1042] [client 172.16.0.8] Conexao com banco de dados falhou: connection timeout
[2026-10-10 14:07:50] [error] [pid 1042] [client 172.16.0.8] Conexao com banco de dados falhou: connection timeout
[2026-10-10 14:10:30] [error] [pid 1042] [client 172.16.0.8] Conexao com banco de dados falhou: connection timeout
```

- **192.168.1.15:** depois das 10 falhas, às 14:11:00 o login respondeu **200**. O ataque de força bruta funcionou, e a conta usada deve ser tratada como comprometida: trocar a senha, invalidar as sessões e bloquear o IP. Também falta um limite de tentativas no login. O ataque foi lento, cerca de uma tentativa por minuto, e passaria por um limite genérico de requisições.
- **10.0.0.99:** 3 tentativas de login com 401. Outra origem atacando o mesmo endpoint, que também merece bloqueio.
- **10.0.0.45:** não tentou login. Procurou caminhos sensíveis (`/admin/config`, `/admin/db_dump`, `/wp-admin`, `/.env`), o padrão de um scanner em busca de painel administrativo e de configuração exposta.
- **172.16.0.8:** os quatro 500 no `/api/v1/checkout` aconteceram nos mesmos horários das quatro falhas de conexão com o banco no `error.log`. Não é ataque: é um cliente legítimo afetado por uma falha de banco. Ele aparece no relatório porque o critério era 4xx ou 5xx, mas a ação aqui é corrigir a conexão com o banco, não bloquear o IP.

## Atividade 4: Edição em lote com sed

Para trocar `PORT=8080` por `PORT=3000` sem abrir editor:

```bash
sed -i 's/^PORT=8080$/PORT=3000/' backend/.env
```

- `s/antigo/novo/` é o comando de substituição.
- `^` e `$` prendem o padrão à linha inteira, então uma linha como `EXPORT=8080` ou `PORT=80801` não seria alterada.
- `-i` (*in-place*) grava a alteração no próprio arquivo. Sem `-i`, o `sed` só escreve o resultado na saída padrão, o que serve para conferir antes. Com `-i.bak`, ele guarda uma cópia do original.

Testei primeiro sem `-i` e depois com `-i` em uma cópia, para manter o `.env` com 8080, que é o estado pedido na Atividade 2:

```text
$ sed 's/^PORT=8080$/PORT=3000/' backend/.env | head -n 1
PORT=3000

$ head -n 1 backend/.env
PORT=8080

$ cp backend/.env env-teste && sed -i 's/^PORT=8080$/PORT=3000/' env-teste && head -n 1 env-teste && rm env-teste
PORT=3000
```

Por que o `sed` é preferível em pipelines de CI/CD:

- **Não é interativo:** o pipeline roda sem terminal e sem ninguém para operar um editor.
- **É reproduzível:** o comando fica no script do pipeline, versionado e revisado em code review, e produz o mesmo resultado em todo servidor e em toda execução.
- **É idempotente com âncoras:** rodar de novo não estraga nada; se a linha já foi trocada, o padrão simplesmente não casa.
- **Deixa rastro:** o log do pipeline mostra exatamente o que foi alterado.
- **Escala:** a mesma alteração pode ser aplicada em vários arquivos ou servidores sem digitação manual, que é onde aparecem os erros.

Para arquivos estruturados como JSON ou YAML, uma ferramenta que entende o formato (`jq`, `yq`) ou um template é mais seguro que substituição de texto.

## Atividade 5: Experimentação com IA (777 em pasta de upload)

Síntese da resposta e das minhas conclusões:

- **Como o 777 vira execução remota de código:** a pasta de upload recebe arquivos de fora. Se ela tem 777 e o servidor web executa scripts nela (PHP, CGI), um atacante envia um arquivo como `shell.php` pelo próprio formulário de upload, ou por outro serviço comprometido da máquina, e depois acessa esse arquivo pelo navegador. O servidor executa o código com o usuário do servidor web (`www-data`), e o atacante passa a rodar comandos no servidor. Com 777, qualquer processo local também pode plantar ou substituir arquivos ali, e o bit `x` liberado para todos facilita a execução.
- **Configuração recomendada:**
  - o código da aplicação pertence a um usuário de deploy, e não ao usuário do servidor web, que só precisa ler: pastas 755 (ou 750 com grupo `www-data`) e arquivos 644 (ou 640);
  - a pasta de upload pertence ao usuário de deploy com grupo `www-data` e permissão 2770: dono e grupo escrevem, outros não têm acesso, e o bit setgid (o `2` na frente) faz os arquivos novos herdarem o grupo da pasta;
  - os arquivos enviados ficam com 640, nunca com `x`.

  ```bash
  sudo chown -R deploy:www-data /var/www/app
  sudo chmod 2770 /var/www/app/uploads
  ```

- **Defesa além das permissões:** desativar a execução de scripts na pasta de upload no servidor web, guardar os uploads fora da pasta pública (ou em um storage de objetos) e servi-los pela aplicação, validar o tipo pelo conteúdo (como o `file` faz, pelos magic numbers) e não pela extensão, renomear os arquivos e limitar o tamanho. Se possível, montar a partição de upload com `noexec`.

A conclusão é a mesma da Atividade 1: a permissão de escrita deve ser dada só a quem precisa escrever, e o que é escrito por terceiros nunca deve poder ser executado.
