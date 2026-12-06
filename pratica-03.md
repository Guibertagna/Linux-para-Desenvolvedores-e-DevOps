# Prática 03: Processos e Recursos do Servidor

Etapa 3 da prática da disciplina **Linux para Desenvolvedores Web** (Módulo 3: Processos, Recursos e Pacotes). Continuação do ambiente `~/app-producao`, no Ubuntu 24.04.

## Aulas do módulo

| Aula | O que foi praticado |
|---|---|
| Identificação e controle de processos | Processo em segundo plano com `&`, `ps aux \| grep` para achar o PID (2ª coluna), `kill` (SIGTERM) e `kill -9` (SIGKILL) |
| Monitoramento de CPU, memória e disco | `htop` (`F6` para ordenar por %CPU ou %MEM, `q` para sair), `free -h` (coluna *available*), `df -h` (Use% da partição `/`) e `du -sh *` |
| Gerenciamento de pacotes com APT | `sudo apt update`, `sudo apt install -y htop curl tree unzip` e descompactação de um release com `tar -xvf` |

## Atividade 1: Execução em background e encerramento gracioso

```text
$ mkdir -p pids

$ python3 -m http.server 8080 --directory backend > logs/api.log 2>&1 &

$ echo $! > pids/api.pid

$ cat pids/api.pid
2951910

$ ps aux | grep "http.server 8080" | grep -v grep
bert     2951910  9.9  0.1  29268 20044 ?        S    17:07   0:00 python3 -m http.server 8080 --directory backend

$ kill -15 $(cat pids/api.pid)

$ ps aux | grep "http.server 8080" | grep -v grep || echo "(nenhum processo encontrado)"
(nenhum processo encontrado)
```

Esperei cerca de um segundo antes do `ps` (para o servidor subir) e depois do `kill` (para o encerramento terminar). O último `ps` confirma que o processo saiu.

### O que fizeram o `&` e o `> logs/api.log 2>&1`

- `&` executa o comando em segundo plano: o shell não espera o servidor terminar e devolve o prompt na hora. O processo continua rodando como um job desse shell.
- `> logs/api.log` redireciona a saída padrão (descritor 1) para o arquivo, apagando o conteúdo anterior.
- `2>&1` manda a saída de erro (descritor 2) para onde o descritor 1 aponta naquele momento, ou seja, o mesmo arquivo. A ordem importa: `2>&1 > logs/api.log` deixaria os erros no terminal. Isso é relevante aqui porque o `http.server` do Python escreve o log de cada requisição na saída de erro.

Resultado: o servidor roda solto, o terminal fica livre e tudo o que ele escreve vai para `logs/api.log`, que o `.gitignore` já ignora pela regra `logs/*.log`.

### O que o `$!` capturou

`$!` é a variável especial com o PID do último processo que o shell colocou em segundo plano, aqui o do `python3` (2951910). Gravar esse número em `pids/api.pid` permite encerrar exatamente aquele processo depois, de outro terminal ou de um script, sem depender de `grep`, que poderia casar com outro processo parecido. É o mesmo padrão dos arquivos `.pid` que os serviços do sistema deixam em `/run`.

O arquivo de PID precisa ser apagado quando o processo termina. Se ficar velho e o sistema reutilizar o número para outro processo, um `kill $(cat pids/api.pid)` mataria o processo errado. Por isso acrescentei `pids/` ao `.gitignore`: o PID é estado de execução, muda a cada start e não tem lugar no repositório.

### SIGTERM × SIGKILL

| | SIGTERM (`kill -15`, padrão do `kill`) | SIGKILL (`kill -9`) |
|---|---|---|
| O que é | um pedido para o processo terminar | o kernel remove o processo na hora |
| O processo pode tratar? | sim: pode capturar o sinal, terminar o que está fazendo e sair (ou até ignorar) | não: não pode ser capturado, bloqueado nem ignorado |
| Código de limpeza roda? | sim, se a aplicação tiver um handler | nunca |

Começar com `kill -9` é péssima prática porque a aplicação não tem chance de se encerrar direito:

- requisições em andamento são cortadas e o cliente recebe a conexão derrubada;
- transações ficam pela metade e conexões com o banco são encerradas sem aviso;
- buffers de log e de arquivos não são gravados em disco;
- arquivos de PID, lock e temporários ficam para trás;
- processos filhos podem ficar órfãos, segurando a porta.

O procedimento correto é o que o systemd e o Docker fazem: enviar SIGTERM, esperar um prazo (o `docker stop` espera 10 segundos) e só então usar SIGKILL, como último recurso.

### Observação: o log ficou vazio

```text
$ ls -l logs/api.log
-rw-rw-r-- 1 bert bert 0 dez  6 17:07 logs/api.log

$ python3 -u -m http.server 8080 --directory backend > logs/api.log 2>&1 & sleep 1; kill -15 $!; sleep 1; cat logs/api.log
Serving HTTP on 0.0.0.0 port 8080 (http://0.0.0.0:8080/) ...
```

Depois do primeiro encerramento, o `logs/api.log` tinha 0 bytes, mesmo com o servidor tendo impresso a mensagem de início. Quando a saída padrão não é um terminal, o Python guarda o que é impresso em um buffer e só grava no arquivo quando o buffer enche. O `http.server` não trata o SIGTERM, então o processo morreu sem esvaziar o buffer e a mensagem se perdeu. Rodando com `-u` (saída sem buffer), a mesma mensagem aparece no log.

Isso mostra na prática por que o encerramento gracioso importa: mesmo com SIGTERM, uma aplicação que não trata o sinal perde dados. Com `kill -9` nem uma aplicação bem escrita conseguiria salvá-los. Em produção, o caminho é usar saída sem buffer (`PYTHONUNBUFFERED=1`) e tratar o SIGTERM (ver Atividade 4).

## Atividade 2: Diagnóstico de hardware e portas de rede

### Memória RAM

```text
$ free -h
               total       usada       livre    compart.  buff/cache  disponível
Mem.:           11Gi       9,9Gi       196Mi       1,3Gi       2,9Gi       1,6Gi
Swap:          4,0Gi       4,0Gi       268Ki
```

| Pergunta | Valor | Coluna |
|---|---|---|
| Memória total | 11 GiB | `total` |
| Em uso pelos processos | 9,9 GiB | `usada` |
| Alocada para buffers/cache | 2,9 GiB | `buff/cache` |
| Disponível para novos programas | 1,6 GiB | `disponível` |

### Armazenamento

```text
$ df -h /
Sist. Arq.      Tam. Usado Disp. Uso% Montado em
/dev/sda2       439G  337G   80G  81% /
```

A partição raiz está com **81%** de uso. As contas não fecham à primeira vista (337 + 80 = 417, e não 439) porque o ext4 reserva, por padrão, 5% dos blocos para o root, e o `Uso%` é calculado sobre o espaço que os usuários comuns podem usar: 337 / (337 + 80) ≈ 81%.

### Porta 8080

```text
$ python3 -m http.server 8080 --directory backend > logs/api.log 2>&1 &

$ echo $! > pids/api.pid

$ cat pids/api.pid
2953140

$ lsof -nP -i :8080
COMMAND     PID USER   FD   TYPE   DEVICE SIZE/OFF NODE NAME
python3 2953140 bert    3u  IPv4 11348439      0t0  TCP *:8080 (LISTEN)

$ ss -ltnp 'sport = :8080'
State  Recv-Q Send-Q Local Address:Port Peer Address:PortProcess
LISTEN 0      5            0.0.0.0:8080      0.0.0.0:*    users:(("python3",pid=2953140,fd=3))

$ kill -15 $(cat pids/api.pid)

$ lsof -nP -i :8080 || echo "porta 8080 livre"
porta 8080 livre
```

Os dois comandos comprovam que o processo **`python3`, PID 2953140**, está escutando (`LISTEN`) na porta 8080 TCP. No `lsof`, `-i :8080` filtra pela porta, `-n` evita a resolução de nomes e `-P` mostra o número da porta em vez do nome do serviço (sem ele, 8080 aparece como `http-alt`). No `ss`, `-l` lista só sockets escutando, `-t` só TCP, `-n` deixa tudo numérico e `-p` mostra o processo dono do socket. Depois do `kill -15`, o `lsof` não encontrou mais nada na porta.

### Como interpretar a memória no Linux

- **livre (196 MiB)** é a memória que não está sendo usada para nada. Esse número baixo não é problema por si só: o Linux usa a RAM sobrando como cache de disco, porque memória parada é memória desperdiçada.
- **buff/cache (2,9 GiB)** são os buffers do kernel e o cache de arquivos lidos recentemente. A maior parte é devolvida automaticamente quando algum processo precisa de memória. A exceção é a coluna `compart.` (1,3 GiB, principalmente tmpfs), que entra no cache mas não pode ser simplesmente descartada.
- **disponível (1,6 GiB)** é a estimativa do kernel de quanto dá para alocar para programas novos sem usar swap: a memória livre mais o cache que pode ser liberado. **É o número que deve ser monitorado.**
- **usada (9,9 GiB)**, nesta versão do `free` (procps-ng 4.0.4), é calculada como `total - disponível`, ou seja, a memória que não pode ser recuperada agora.
- **Swap:** os 4 GiB estão ocupados. O sistema já precisou mandar páginas da RAM para o disco.

### Resultado do checklist

Esta máquina é a minha estação de trabalho, com vários programas abertos, e não um servidor dedicado. Mesmo assim, o checklist mostra o que eu olharia antes de colocar a aplicação em produção:

- **Memória: reprovado.** Só 1,6 GiB disponível e swap cheia indicam pressão de memória. Um serviço novo aqui arriscaria lentidão por troca com o disco ou o OOM killer encerrando processos. Seria preciso liberar memória ou aumentar a RAM, e configurar alerta pela coluna `disponível`, não pela `livre`.
- **Disco: atenção.** 81% ainda funciona, mas logs crescem rápido. Rotação de logs (`logrotate`) e alerta entre 85% e 90% são o mínimo.
- **Porta: aprovado, com ressalva.** A 8080 estava livre e foi liberada no encerramento gracioso. Mas o servidor escutou em `0.0.0.0`, todas as interfaces de rede. Em produção, a aplicação deveria escutar só em `127.0.0.1`, atrás de um proxy reverso, ou a porta deveria ser restringida no firewall.

## Atividade 3: VIRT, RES e SHR no top/htop

Com a API rodando, coletei as métricas do próprio processo:

```text
$ top -b -n 1 -p $(cat pids/api.pid) | tail -n 2
    PID USUARIO   PR  NI    VIRT    RES    SHR S  %CPU  %MEM    TEMPO+ COMANDO
2953140 bert      20   0   29268  20048  10668 S   0,0   0,2   0:00.04 python3

$ ps -o pid,vsz,rss,comm -p $(cat pids/api.pid)
    PID    VSZ   RSS COMMAND
2953140  29268 20048 python3

$ grep -E "^(Rss|Pss|Shared_Clean|Shared_Dirty|Private_Clean|Private_Dirty):" /proc/$(cat pids/api.pid)/smaps_rollup
Rss:               20048 kB
Pss:               14707 kB
Shared_Clean:       6272 kB
Shared_Dirty:          0 kB
Private_Clean:      4396 kB
Private_Dirty:      9380 kB
```

| Coluna | O que é | Valor no servidor |
|---|---|---|
| **VIRT** (*Virtual Image*) | todo o espaço de endereçamento virtual do processo: código, bibliotecas, heap, pilhas, arquivos mapeados e memória reservada que talvez nunca seja usada. Não representa RAM ocupada | 29.268 KiB (~28,6 MiB) |
| **RES** (*Resident Size*) | a parte que está de fato na memória física agora, incluindo páginas compartilhadas | 20.048 KiB (~19,6 MiB) |
| **SHR** (*Shared Memory*) | a parte do RES que pode ser compartilhada com outros processos, como o código das bibliotecas (a mesma `libc` carregada uma vez serve a vários processos) | 10.668 KiB (~10,4 MiB) |

**A métrica que reflete a memória física ocupada é o RES.** O VIRT engana: para comparar, um processo Node.js vazio (`node -e 'setTimeout(() => {}, 3000)'`) mostrou aqui VSZ de 1.274.736 KiB (~1,2 GiB) e RSS de 39.824 KiB (~39 MiB), porque o V8 reserva espaço de endereçamento que não usa.

O RES também tem um limite: ele conta as páginas compartilhadas inteiras em cada processo. Somar o RES de vários workers da mesma aplicação superestima o consumo. Para uma conta exata existem o PSS (*Proportional Set Size*, que divide cada página compartilhada entre os processos que a usam) e a memória privada (USS), que aparecem em `/proc/<pid>/smaps_rollup`. Neste processo, o RES é 20.048 kB, o PSS 14.707 kB e a memória exclusiva (Private_Clean + Private_Dirty) 13.776 kB.

## Atividade 4: Experimentação com IA (kill -9 e graceful shutdown)

Principais pontos que aprendi:

- **O que o `kill -9` deixa para trás.** O kernel fecha os descritores do processo, inclusive os sockets, mas sem a cooperação da aplicação: respostas param pela metade e conexões são derrubadas, às vezes com RST.
- **TIME_WAIT não é "porta presa".** É o estado normal do lado que fecha a conexão TCP primeiro, e dura 60 segundos no Linux. Ele só atrapalha se o servidor reiniciar na hora sem a opção `SO_REUSEADDR`: aí o `bind` falha com `Address already in use`. O Node.js e o `http.server` do Python já ativam essa opção.
- **O caso real de porta presa.** Um caso comum é processo filho órfão: matar com `-9` um processo pai (o `npm start`, por exemplo) deixa o filho (o `node`) vivo, segurando a porta. Com SIGTERM, o pai consegue repassar o sinal.
- **Conexões órfãs no banco.** O banco só percebe que o cliente sumiu quando recebe o fechamento da conexão. Se a máquina ou a rede caiu, isso pode levar horas, até o keepalive do TCP. Enquanto isso, a transação aberta segura locks e a conexão ocupa uma vaga do `max_connections`.

Encerramento gracioso, passo a passo:

1. capturar o SIGTERM;
2. parar de aceitar conexões novas (e sair do balanceador de carga);
3. esperar as requisições em andamento terminarem, com um prazo máximo;
4. fechar os recursos: pool do banco, filas, arquivos, buffers de log;
5. sair com código 0. Se o prazo estourar, o orquestrador manda SIGKILL.

Node.js:

```js
process.on('SIGTERM', () => {
  console.log('SIGTERM recebido, encerrando...')
  server.close(async () => { // para de aceitar conexões e espera as que estão abertas
    await pool.end()         // fecha o pool do banco
    process.exit(0)
  })
  setTimeout(() => process.exit(1), 10_000).unref() // prazo máximo
})
```

Python:

```python
import signal
from http.server import ThreadingHTTPServer, SimpleHTTPRequestHandler

server = ThreadingHTTPServer(('0.0.0.0', 8080), SimpleHTTPRequestHandler)
server.daemon_threads = False  # server_close() espera as requisições em andamento


def encerrar(signum, frame):
    raise SystemExit(0)  # interrompe o serve_forever() e cai no finally


signal.signal(signal.SIGTERM, encerrar)
try:
    server.serve_forever()
finally:
    server.server_close()  # fecha o socket; aqui também fecharia o banco
```

Com o `SystemExit`, o Python faz o encerramento normal, que também esvazia o buffer da saída padrão. Teria evitado o log vazio da Atividade 1.
