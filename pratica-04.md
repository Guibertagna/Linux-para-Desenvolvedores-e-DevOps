# Prática 04: Testes HTTP e Acesso Remoto SSH

Etapa 4 da prática da disciplina **Linux para Desenvolvedores Web** (Módulo 4: Redes, Testes HTTP e SSH). Continuação do ambiente `~/app-producao`, no Ubuntu 24.04.

## Aulas do módulo

| Aula | O que foi praticado |
|---|---|
| Inspeção de rede e testes com curl | `ip a` (loopback `127.0.0.1` e IP da interface local), `ss -tuln` e `ss -tuln \| grep 8080` (estado `LISTEN`) e `curl -I http://localhost:8080` |
| Conexões seguras com chaves SSH | `ssh-keygen -t ed25519 -C "aluno@pos.com"`, conteúdo de `~/.ssh` (chave privada × chave pública) e `cat ~/.ssh/id_ed25519.pub` para cadastrar a chave em serviços como o GitHub |
| Variáveis de ambiente e aliases | Variável local × `export`, `export NODE_ENV=production`, variável e alias permanentes no `~/.bashrc` (`alias ll='ls -lah'`) e `source ~/.bashrc` |

## Atividade 1: Execução e diagnóstico HTTP com shell scripting

```text
$ python3 -m http.server 8080 --directory backend > logs/api.log 2>&1 &

$ ss -tuln | grep 8080
tcp   LISTEN 0      5            0.0.0.0:8080       0.0.0.0:*

$ curl -I http://localhost:8080/api/server.js
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.12.3
Date: Sun, 06 Dec 2026 20:12:28 GMT
Content-type: text/javascript
Content-Length: 989
Last-Modified: Thu, 08 Oct 2026 22:51:17 GMT

$ curl -s -I http://localhost:8080 | head -n 1
HTTP/1.0 200 OK
```

O último comando é o que o alias `check-api` executa; testei antes de criar o alias. Variável e alias permanentes:

```bash
echo 'export APP_API_URL="http://localhost:8080"' >> ~/.bashrc
echo "alias check-api='curl -s -I \$APP_API_URL | head -n 1'" >> ~/.bashrc
source ~/.bashrc
check-api
pkill -f "http.server 8080" 2>/dev/null || true
```

```text
$ check-api
PENDENTE: colar aqui a saída do check-api
```

O `\$` na segunda linha impede que o shell troque `$APP_API_URL` pelo valor na hora de gravar. A variável só é lida quando o alias é executado, então mudar o `APP_API_URL` depois muda o destino do `check-api`.

### O que o `curl -I` retornou

O `-I` faz uma requisição `HEAD`: pede só os cabeçalhos, sem o corpo. É a forma rápida de saber se um endpoint responde, e com o quê, sem baixar o arquivo.

| Cabeçalho | Significado |
|---|---|
| `HTTP/1.0 200 OK` | versão do protocolo e código de status. 200 é sucesso. As famílias são 2xx (sucesso), 3xx (redirecionamento), 4xx (erro do cliente, como os 401, 403 e 404 da Etapa 2) e 5xx (erro do servidor, como os 500). O servidor simples do Python fala HTTP/1.0 |
| `Server: SimpleHTTP/0.6 Python/3.12.3` | o software que respondeu, com a versão exata. Em produção é comum esconder ou reduzir esse cabeçalho (no nginx, `server_tokens off`), porque ele ajuda um atacante a procurar vulnerabilidades conhecidas daquela versão |
| `Content-type: text/javascript` | o tipo MIME do conteúdo, que diz ao cliente como interpretar o corpo: o navegador decide por ele se executa, exibe ou baixa. O Python deduziu o tipo pela extensão `.js` |
| `Content-Length: 989` | o tamanho do corpo em bytes, igual aos 989 bytes que o `stat` mostrou na Etapa 1 |
| `Last-Modified` | a data de modificação do arquivo (19:51:17 em Brasília, a mesma do `stat`), usada pelo cache: o cliente pode perguntar "mudou desde então?" e receber um `304 Not Modified` |
| `Date` | o horário do servidor, sempre em GMT |

### Para que serve o `~/.bashrc` e por que usar `source`

O `~/.bashrc` é um script que o bash executa automaticamente toda vez que abre um shell interativo, ou seja, cada aba nova de terminal. É onde ficam as personalizações do usuário: aliases, variáveis exportadas, prompt, acréscimos ao `PATH`, funções.

O terminal que já estava aberto leu o arquivo quando começou, então as linhas acrescentadas com `echo >>` só valeriam em terminais novos. O `source ~/.bashrc` (ou `. ~/.bashrc`) executa o arquivo **dentro do shell atual**, e por isso o alias e a variável passam a existir na mesma hora. Rodar `bash ~/.bashrc` não resolveria: o arquivo rodaria em um processo filho, e tudo o que ele definisse sumiria quando esse processo terminasse. O `export` faz o `APP_API_URL` virar variável de ambiente, herdada pelos programas que o shell inicia (o `curl` do alias, um `node`, um script).

Um detalhe que conferi no `~/.bashrc` do Ubuntu: ele começa com `case $- in *i*) ;; *) return;; esac`, que encerra o arquivo logo no início quando o shell não é interativo. Em scripts, no cron e em pipelines de CI, nada do que vem depois é carregado, nem o `APP_API_URL` nem o `check-api`. Configuração de serviço deve ficar no próprio serviço (`Environment=` no systemd, ou o `.env` da aplicação), não no `.bashrc`.

### Observação de segurança: o `.env` estava sendo servido

```text
$ curl -s http://localhost:8080/ | grep -o 'href="[^"]*"'
href=".env"
href="api/"

$ curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/.env
200
```

O `http.server` foi iniciado com `--directory backend`, então tudo dentro de `backend/` fica público, inclusive o `.env` com as credenciais. A listagem da raiz mostra o arquivo, e um `GET /.env` responde 200. O `chmod 600` da Etapa 2 não protege nesse caso, porque o servidor roda com o mesmo usuário dono do arquivo. E ele escuta em `0.0.0.0`, então qualquer máquina da rede que alcance a porta 8080 consegue baixar o arquivo.

É exatamente o que o IP 10.0.0.45 procurava no log da Etapa 2 (`GET /.env`). A correção é nunca servir uma pasta que contenha segredos: servir só o que é público (por exemplo, `frontend/public`), escutar em `127.0.0.1` atrás de um proxy reverso e bloquear arquivos ocultos no proxy (no nginx, `location ~ /\. { deny all; }`).

## Atividade 2: Governança criptográfica SSH

```bash
ssh-keygen -t ed25519 -C "deploy@app-producao.local" -f ~/.ssh/id_ed25519_app -N ""
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519_app
chmod 644 ~/.ssh/id_ed25519_app.pub
cat ~/.ssh/id_ed25519_app.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
ls -la ~/.ssh
```

```text
PENDENTE: colar aqui a saída do ssh-keygen e do ls -la ~/.ssh
```

Opções do `ssh-keygen`:

- `-t ed25519`: algoritmo de curva elíptica Ed25519, com chaves curtas, assinatura rápida e segurança equivalente a uma RSA bem maior.
- `-C "deploy@app-producao.local"`: comentário gravado no fim da chave pública, para identificar de quem é a chave no `authorized_keys`.
- `-f ~/.ssh/id_ed25519_app`: caminho do par. A pública vai para o mesmo nome com `.pub`. Um nome próprio evita sobrescrever a chave pessoal `id_ed25519`.
- `-N ""`: passphrase vazia. Um deploy automatizado não tem ninguém para digitar senha, mas isso faz do arquivo a única proteção: quem copiar a chave privada entra. Por isso ela deve existir só no cofre de segredos do CI/CD, e a linha no `authorized_keys` pode ser restringida com opções como `from="IP_DO_CI"`, `no-pty` e `no-port-forwarding`.

Fundamentação de cada permissão:

| Caminho | Octal | Simbólico | Por quê |
|---|---|---|---|
| `~/.ssh` | 700 | `drwx------` | só o dono lista, entra e cria arquivos na pasta. Os outros usuários nem descobrem quais chaves existem |
| `~/.ssh/id_ed25519_app` (privada) | 600 | `-rw-------` | é o segredo que prova a identidade. Só o dono lê, e o cliente SSH se recusa a usar a chave se o grupo ou os outros puderem acessá-la (ver Atividade 4) |
| `~/.ssh/id_ed25519_app.pub` (pública) | 644 | `-rw-r--r--` | é a parte que pode ser distribuída. Qualquer um pode ler, mas só o dono altera |
| `~/.ssh/authorized_keys` | 600 | `-rw-------` | é a lista de quem pode entrar como este usuário. Se outro usuário pudesse escrever nela, bastaria acrescentar a própria chave para ganhar acesso. Com `StrictModes yes` (o padrão), o `sshd` recusa o arquivo se ele, a pasta `~/.ssh` ou a home tiverem escrita liberada para outros |

## Atividade 3: Hardening do daemon OpenSSH

As três diretivas no `/etc/ssh/sshd_config`:

| Diretiva | O que faz |
|---|---|
| `PasswordAuthentication no` | desliga o login por senha. Sem senha para adivinhar, o alvo dos ataques de força bruta desaparece |
| `PermitRootLogin no` | impede o login direto como root. O administrador entra com o próprio usuário e usa `sudo`, o que deixa no log quem fez o quê e obriga o atacante a descobrir também um nome de usuário. `root` é o primeiro usuário que todo robô tenta. Uma alternativa intermediária é `prohibit-password` (root só com chave) |
| `PubkeyAuthentication yes` | mantém ligada a autenticação por chave pública (já é o padrão), que passa a ser a forma de entrar quando a senha é desligada |

Para aplicar sem se trancar para fora do servidor:

1. cadastrar a chave e testar o login com ela **antes** de desligar a senha;
2. no Ubuntu, colocar as diretivas em um arquivo de `/etc/ssh/sshd_config.d/`. O `sshd_config` inclui essa pasta no topo, e para cada diretiva vale o primeiro valor lido, então um arquivo como `50-cloud-init.conf` com `PasswordAuthentication yes` pode anular a alteração feita no fim do arquivo principal;
3. validar com `sudo sshd -t` e conferir o valor efetivo com `sudo sshd -T | grep -E 'passwordauthentication|permitrootlogin|pubkeyauthentication'`;
4. aplicar com `sudo systemctl reload ssh` e testar em uma sessão nova, mantendo a atual aberta até confirmar que o acesso funciona.

**Por que senha na porta 22 é vulnerável:** robôs varrem a internet o tempo todo, e qualquer servidor com a porta 22 aberta recebe milhares de tentativas de login por dia. Eles combinam usuários comuns (`root`, `admin`, `ubuntu`) com listas de senhas vazadas e de dicionário. O ataque é barato, automático e paralelo; uma senha criada por pessoa tem pouca entropia e, com tentativas suficientes, as fracas caem. Foi o que aconteceu no log da Etapa 2, em que o IP 192.168.1.15 acertou o login depois de 10 tentativas. Uma chave Ed25519 tem cerca de 128 bits de segurança, impossível de adivinhar na prática. Medidas complementares: `fail2ban`, firewall liberando a porta 22 só para IPs conhecidos e, se possível, MFA. Trocar a porta reduz o ruído no log, mas não é proteção.

## Atividade 4: Experimentação com IA ("Permissions are too open")

Testei com uma chave descartável, criada só para isso e apagada em seguida:

```text
$ ssh-keygen -q -t ed25519 -N "" -C teste -f chave-teste && chmod 644 chave-teste && ssh-keygen -y -f chave-teste; rm -f chave-teste chave-teste.pub
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
Permissions 0644 for 'chave-teste' are too open.
It is required that your private key files are NOT accessible by others.
This private key will be ignored.
Load key "chave-teste": bad permissions
```

Resumo:

- **A chave privada é a identidade.** Se o grupo ou os outros usuários podem lê-la, qualquer conta ou processo da máquina, inclusive um serviço comprometido, pode copiá-la e se autenticar como o dono em todos os servidores que confiam nela. E a cópia não deixa rastro: a chave original continua igual.
- **Falhar fechado.** O cliente não tem como saber se a chave já foi copiada, mas se recusa a usá-la nesse estado e obriga o dono a corrigir a permissão. É uma decisão de projeto: um aviso seria ignorado, a recusa não. Qualquer permissão para o grupo ou para os outros já bloqueia o uso, e por isso a chave privada fica com 600 (ou 400, só leitura).
- **Relação com o menor privilégio.** Cada parte recebe só o acesso de que precisa: a chave privada e o `authorized_keys`, só o dono (600); a pasta `~/.ssh`, só o dono (700); a chave pública, leitura para todos (644), porque foi feita para ser distribuída. O servidor aplica a mesma regra do lado dele com o `StrictModes`.
