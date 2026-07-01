# Guia Pratico: Sincronizacao e Comunicacao entre Processos em C

**Disciplina:** Sistemas Operacionais | IFPE Campus Recife | Prof. Tiago Falcao
**Referencia:** Tanenbaum, Sistemas Operacionais Modernos, 5a ed., Cap. 2.4

Voce vai precisar apenas de um terminal Linux aberto. Nada para instalar ou baixar.

**Como criar os arquivos:** escolha uma das duas formas abaixo. As duas funcionam, use a que preferir.

> **Opcao A: pelo terminal**
> Cole o bloco `cat > arquivo.c << 'EOF' ... EOF` direto no terminal. O arquivo e criado automaticamente.

> **Opcao B: pelo VSCode ou qualquer editor**
> Crie um arquivo novo com o nome indicado, cole o codigo dentro e salve. Depois abra o terminal integrado na mesma pasta e compile.

---

## Etapa 1: A condicao de corrida

### O que vai acontecer

4 threads incrementam o mesmo contador global sem nenhuma protecao. O resultado esperado e **12.000**, mas o valor obtido vai ser muito menor. Isso e a **condicao de corrida**: duas threads acessam o mesmo dado ao mesmo tempo e uma sobrescreve o trabalho da outra.

A operacao `contador++` parece simples, mas o processador executa ela em 3 passos separados:

```
1. LE  o valor atual do contador para uma variavel local
2. SOMA 1 nessa variavel local
3. ESCREVE o resultado de volta no contador
```

O escalonador pode pausar uma thread entre os passos 1 e 3. Outra thread entra, le o valor desatualizado, faz a conta dela e escreve. Quando a primeira volta, ela escreve em cima com o valor antigo que ela tinha. Um incremento some.

O `sched_yield()` no codigo forca essa troca de contexto exatamente nesse ponto, garantindo que o erro apareca em qualquer maquina.

### Criar o arquivo: `01_condicao_corrida.c`

**Opcao A: terminal**
```bash
cat > 01_condicao_corrida.c << 'EOF'
#include <stdio.h>
#include <pthread.h>
#include <sched.h>

#define NUM_THREADS  4
#define INCREMENTOS  3000L

long contador = 0;  /* recurso compartilhado, sem nenhuma protecao */

void *tarefa_incrementar(void *arg) {
    for (long i = 0; i < INCREMENTOS; i++) {
        long temp = contador;  /* PASSO 1: le o valor atual      */
        sched_yield();         /* forca a troca de contexto aqui */
        temp = temp + 1;       /* PASSO 2: soma 1 localmente     */
        contador = temp;       /* PASSO 3: escreve de volta      */
    }
    return NULL;
}

int main(void) {
    pthread_t threads[NUM_THREADS];
    long esperado = (long)NUM_THREADS * INCREMENTOS;

    printf("Iniciando %d threads, cada uma incrementando %ld vezes...\n",
           NUM_THREADS, INCREMENTOS);

    for (int i = 0; i < NUM_THREADS; i++)
        pthread_create(&threads[i], NULL, tarefa_incrementar, NULL);
    for (int i = 0; i < NUM_THREADS; i++)
        pthread_join(threads[i], NULL);

    printf("\n--- RESULTADO ---\n");
    printf("Valor esperado : %ld\n", esperado);
    printf("Valor obtido   : %ld\n", contador);
    printf("Itens perdidos : %ld  (deveria ser 0)\n", esperado - contador);
    return 0;
}
EOF
```

**Opcao B: editor**
Crie o arquivo `01_condicao_corrida.c` e cole o codigo abaixo dentro:

```c
#include <stdio.h>
#include <pthread.h>
#include <sched.h>

#define NUM_THREADS  4
#define INCREMENTOS  3000L

long contador = 0;  /* recurso compartilhado, sem nenhuma protecao */

void *tarefa_incrementar(void *arg) {
    for (long i = 0; i < INCREMENTOS; i++) {
        long temp = contador;  /* PASSO 1: le o valor atual      */
        sched_yield();         /* forca a troca de contexto aqui */
        temp = temp + 1;       /* PASSO 2: soma 1 localmente     */
        contador = temp;       /* PASSO 3: escreve de volta      */
    }
    return NULL;
}

int main(void) {
    pthread_t threads[NUM_THREADS];
    long esperado = (long)NUM_THREADS * INCREMENTOS;

    printf("Iniciando %d threads, cada uma incrementando %ld vezes...\n",
           NUM_THREADS, INCREMENTOS);

    for (int i = 0; i < NUM_THREADS; i++)
        pthread_create(&threads[i], NULL, tarefa_incrementar, NULL);
    for (int i = 0; i < NUM_THREADS; i++)
        pthread_join(threads[i], NULL);

    printf("\n--- RESULTADO ---\n");
    printf("Valor esperado : %ld\n", esperado);
    printf("Valor obtido   : %ld\n", contador);
    printf("Itens perdidos : %ld  (deveria ser 0)\n", esperado - contador);
    return 0;
}
```

### Compilar e executar

```bash
gcc -O0 -pthread 01_condicao_corrida.c -o 01_condicao_corrida
./01_condicao_corrida
```

### Saida esperada

```
Iniciando 4 threads, cada uma incrementando 3000 vezes...

--- RESULTADO ---
Valor esperado : 12000
Valor obtido   : 3001
Itens perdidos : 8999  (deveria ser 0)
```

O valor obtido muda a cada execucao, mas nunca chega em 12.000.

> **Por que?** As 4 threads leem e escrevem `contador` ao mesmo tempo sem nenhum controle. O `sched_yield()` entre os passos 1 e 3 forca o escalonador a trocar de thread exatamente no momento critico, deixando o bug visivel e garantido. Em producao esse erro aparece e desaparece de forma aleatoria, o que torna condicoes de corrida um dos tipos de bug mais dificeis de rastrear.

---

## Etapa 2: Corrigindo com mutex

### O que vai acontecer

O mesmo problema da Etapa 1, agora corrigido com um **mutex**. Mutex significa Mutual Exclusion. Funciona como a chave de uma sala com uma unica copia: so quem tem a chave pode entrar. Quem nao tem fica bloqueado do lado de fora ate a chave ser devolvida.

- `pthread_mutex_lock`: pede a chave. Se outra thread estiver com ela, fica bloqueado ate ela ser liberada.
- `pthread_mutex_unlock`: devolve a chave. Automaticamente desbloqueia a proxima thread que estava esperando.

O `sched_yield()` continua no codigo, continuamos forcando a troca de contexto no mesmo ponto critico. Mas agora nao importa: a thread que tenta entrar ve o mutex travado e fica bloqueada. So uma por vez.

### Criar o arquivo: `02_mutex_corrigido.c`

**Opcao A: terminal**
```bash
cat > 02_mutex_corrigido.c << 'EOF'
#include <stdio.h>
#include <pthread.h>
#include <sched.h>

#define NUM_THREADS  4
#define INCREMENTOS  3000L

long contador = 0;
pthread_mutex_t trava = PTHREAD_MUTEX_INITIALIZER;  /* a chave da sala */

void *tarefa_incrementar(void *arg) {
    for (long i = 0; i < INCREMENTOS; i++) {
        pthread_mutex_lock(&trava);   /* pede a chave; bloqueia se em uso */

        long temp = contador;
        sched_yield();                /* troca de contexto forcada...     */
        temp = temp + 1;
        contador = temp;              /* ...mas protegida pelo mutex      */

        pthread_mutex_unlock(&trava); /* devolve a chave                  */
    }
    return NULL;
}

int main(void) {
    pthread_t threads[NUM_THREADS];
    long esperado = (long)NUM_THREADS * INCREMENTOS;

    printf("Iniciando %d threads, cada uma incrementando %ld vezes (com mutex)...\n",
           NUM_THREADS, INCREMENTOS);

    for (int i = 0; i < NUM_THREADS; i++)
        pthread_create(&threads[i], NULL, tarefa_incrementar, NULL);
    for (int i = 0; i < NUM_THREADS; i++)
        pthread_join(threads[i], NULL);

    printf("\n--- RESULTADO ---\n");
    printf("Valor esperado : %ld\n", esperado);
    printf("Valor obtido   : %ld\n", contador);
    printf("Itens perdidos : %ld  (agora tem que ser 0)\n", esperado - contador);

    pthread_mutex_destroy(&trava);
    return 0;
}
EOF
```

**Opcao B: editor**
Crie o arquivo `02_mutex_corrigido.c` e cole o codigo abaixo dentro:

```c
#include <stdio.h>
#include <pthread.h>
#include <sched.h>

#define NUM_THREADS  4
#define INCREMENTOS  3000L

long contador = 0;
pthread_mutex_t trava = PTHREAD_MUTEX_INITIALIZER;  /* a chave da sala */

void *tarefa_incrementar(void *arg) {
    for (long i = 0; i < INCREMENTOS; i++) {
        pthread_mutex_lock(&trava);   /* pede a chave; bloqueia se em uso */

        long temp = contador;
        sched_yield();                /* troca de contexto forcada...     */
        temp = temp + 1;
        contador = temp;              /* ...mas protegida pelo mutex      */

        pthread_mutex_unlock(&trava); /* devolve a chave                  */
    }
    return NULL;
}

int main(void) {
    pthread_t threads[NUM_THREADS];
    long esperado = (long)NUM_THREADS * INCREMENTOS;

    printf("Iniciando %d threads, cada uma incrementando %ld vezes (com mutex)...\n",
           NUM_THREADS, INCREMENTOS);

    for (int i = 0; i < NUM_THREADS; i++)
        pthread_create(&threads[i], NULL, tarefa_incrementar, NULL);
    for (int i = 0; i < NUM_THREADS; i++)
        pthread_join(threads[i], NULL);

    printf("\n--- RESULTADO ---\n");
    printf("Valor esperado : %ld\n", esperado);
    printf("Valor obtido   : %ld\n", contador);
    printf("Itens perdidos : %ld  (agora tem que ser 0)\n", esperado - contador);

    pthread_mutex_destroy(&trava);
    return 0;
}
```

### Compilar e executar

```bash
gcc -O0 -pthread 02_mutex_corrigido.c -o 02_mutex_corrigido
./02_mutex_corrigido
```

### Saida esperada

```
Iniciando 4 threads, cada uma incrementando 3000 vezes (com mutex)...

--- RESULTADO ---
Valor esperado : 12000
Valor obtido   : 12000
Itens perdidos : 0  (agora tem que ser 0)
```

Sempre 12.000, em qualquer execucao.

> **Por que?** O mutex garante que apenas uma thread por vez acesse o `contador`. Quando Thread B chama `mutex_lock` e ve o mutex travado pela Thread A, o proprio SO bloqueia Thread B e so a acorda quando Thread A chamar `mutex_unlock`. Os 3 passos de cada thread agora sao sempre executados sem interrupcao de outra thread.

---

## Etapa 3: Produtor-Consumidor com semaforos

### O que vai acontecer

Dois processos compartilham um **buffer circular de tamanho fixo**. O produtor insere itens; o consumidor retira. As regras:

- O produtor **nao pode inserir** se o buffer estiver cheio. Ele espera o consumidor liberar espaco.
- O consumidor **nao pode retirar** se o buffer estiver vazio. Ele espera o produtor inserir algo.
- Os dois **nao podem acessar o buffer ao mesmo tempo**.

A solucao usa 3 semaforos. Um semaforo e uma variavel especial com duas operacoes atomicas:

- `sem_wait` (down): decrementa o valor. Se ja for 0, **bloqueia o processo** ate alguem incrementar.
- `sem_post` (up): incrementa o valor e **desbloqueia** quem estiver esperando.

| Semaforo | Valor inicial | Proposito |
|---|---|---|
| `espacosLivres` | 3 (N do buffer) | Conta posicoes vazias. Produtor espera aqui se buffer cheio. |
| `itensProntos` | 0 | Conta itens disponiveis. Consumidor espera aqui se buffer vazio. |
| `mutexBuffer` | 1 | Garante que so um acessa o buffer por vez. |

### Criar o arquivo: `03_produtor_consumidor_semaforos.c`

**Opcao A: terminal**
```bash
cat > 03_produtor_consumidor_semaforos.c << 'EOF'
#include <stdio.h>
#include <unistd.h>
#include <pthread.h>
#include <semaphore.h>

#define TAMANHO_BUFFER  3
#define TOTAL_ITENS     10

int buffer[TAMANHO_BUFFER];
int posicao_inserir = 0;
int posicao_remover = 0;

sem_t espacosLivres;  /* comeca em N: buffer todo vazio      */
sem_t itensProntos;   /* comeca em 0: nenhum item disponivel */
pthread_mutex_t mutexBuffer = PTHREAD_MUTEX_INITIALIZER;

void *produtor(void *arg) {
    for (int item = 1; item <= TOTAL_ITENS; item++) {
        usleep(60000);

        printf("[PRODUTOR] item %d pronto, tentando inserir...\n", item);
        sem_wait(&espacosLivres);
        pthread_mutex_lock(&mutexBuffer);

        buffer[posicao_inserir] = item;
        printf("[PRODUTOR] >> inseriu item %d na posicao %d\n", item, posicao_inserir);
        posicao_inserir = (posicao_inserir + 1) % TAMANHO_BUFFER;

        pthread_mutex_unlock(&mutexBuffer);
        sem_post(&itensProntos);
    }
    printf("[PRODUTOR] terminou.\n");
    return NULL;
}

void *consumidor(void *arg) {
    for (int i = 0; i < TOTAL_ITENS; i++) {
        printf("           [CONSUMIDOR] tentando retirar...\n");
        sem_wait(&itensProntos);
        pthread_mutex_lock(&mutexBuffer);

        int item = buffer[posicao_remover];
        printf("           [CONSUMIDOR] >> retirou item %d da posicao %d\n", item, posicao_remover);
        posicao_remover = (posicao_remover + 1) % TAMANHO_BUFFER;

        pthread_mutex_unlock(&mutexBuffer);
        sem_post(&espacosLivres);

        usleep(180000);
    }
    printf("           [CONSUMIDOR] terminou.\n");
    return NULL;
}

int main(void) {
    pthread_t t_prod, t_cons;

    sem_init(&espacosLivres, 0, TAMANHO_BUFFER);
    sem_init(&itensProntos,  0, 0);

    printf("Buffer: %d posicoes | Total de itens: %d\n\n", TAMANHO_BUFFER, TOTAL_ITENS);

    pthread_create(&t_prod, NULL, produtor,   NULL);
    pthread_create(&t_cons, NULL, consumidor, NULL);
    pthread_join(t_prod, NULL);
    pthread_join(t_cons, NULL);

    sem_destroy(&espacosLivres);
    sem_destroy(&itensProntos);
    pthread_mutex_destroy(&mutexBuffer);

    printf("\nFim: nenhum item perdido, repetido ou fora de ordem.\n");
    return 0;
}
EOF
```

**Opcao B: editor**
Crie o arquivo `03_produtor_consumidor_semaforos.c` e cole o codigo abaixo dentro:

```c
#include <stdio.h>
#include <unistd.h>
#include <pthread.h>
#include <semaphore.h>

#define TAMANHO_BUFFER  3
#define TOTAL_ITENS     10

int buffer[TAMANHO_BUFFER];
int posicao_inserir = 0;
int posicao_remover = 0;

sem_t espacosLivres;  /* comeca em N: buffer todo vazio      */
sem_t itensProntos;   /* comeca em 0: nenhum item disponivel */
pthread_mutex_t mutexBuffer = PTHREAD_MUTEX_INITIALIZER;

void *produtor(void *arg) {
    for (int item = 1; item <= TOTAL_ITENS; item++) {
        usleep(60000);

        printf("[PRODUTOR] item %d pronto, tentando inserir...\n", item);
        sem_wait(&espacosLivres);
        pthread_mutex_lock(&mutexBuffer);

        buffer[posicao_inserir] = item;
        printf("[PRODUTOR] >> inseriu item %d na posicao %d\n", item, posicao_inserir);
        posicao_inserir = (posicao_inserir + 1) % TAMANHO_BUFFER;

        pthread_mutex_unlock(&mutexBuffer);
        sem_post(&itensProntos);
    }
    printf("[PRODUTOR] terminou.\n");
    return NULL;
}

void *consumidor(void *arg) {
    for (int i = 0; i < TOTAL_ITENS; i++) {
        printf("           [CONSUMIDOR] tentando retirar...\n");
        sem_wait(&itensProntos);
        pthread_mutex_lock(&mutexBuffer);

        int item = buffer[posicao_remover];
        printf("           [CONSUMIDOR] >> retirou item %d da posicao %d\n", item, posicao_remover);
        posicao_remover = (posicao_remover + 1) % TAMANHO_BUFFER;

        pthread_mutex_unlock(&mutexBuffer);
        sem_post(&espacosLivres);

        usleep(180000);
    }
    printf("           [CONSUMIDOR] terminou.\n");
    return NULL;
}

int main(void) {
    pthread_t t_prod, t_cons;

    sem_init(&espacosLivres, 0, TAMANHO_BUFFER);
    sem_init(&itensProntos,  0, 0);

    printf("Buffer: %d posicoes | Total de itens: %d\n\n", TAMANHO_BUFFER, TOTAL_ITENS);

    pthread_create(&t_prod, NULL, produtor,   NULL);
    pthread_create(&t_cons, NULL, consumidor, NULL);
    pthread_join(t_prod, NULL);
    pthread_join(t_cons, NULL);

    sem_destroy(&espacosLivres);
    sem_destroy(&itensProntos);
    pthread_mutex_destroy(&mutexBuffer);

    printf("\nFim: nenhum item perdido, repetido ou fora de ordem.\n");
    return 0;
}
```

### Compilar e executar

```bash
gcc -O0 -pthread 03_produtor_consumidor_semaforos.c -o 03_pc
./03_pc
```

### Saida esperada

```
Buffer: 3 posicoes | Total de itens: 10

[PRODUTOR] item 1 pronto, tentando inserir...
[PRODUTOR] >> inseriu item 1 na posicao 0
           [CONSUMIDOR] tentando retirar...
           [CONSUMIDOR] >> retirou item 1 da posicao 0
[PRODUTOR] item 2 pronto, tentando inserir...
[PRODUTOR] >> inseriu item 2 na posicao 1
[PRODUTOR] item 3 pronto, tentando inserir...
[PRODUTOR] >> inseriu item 3 na posicao 2
[PRODUTOR] item 4 pronto, tentando inserir...
           [CONSUMIDOR] >> retirou item 2 da posicao 1
[PRODUTOR] >> inseriu item 4 na posicao 0
...
Fim: nenhum item perdido, repetido ou fora de ordem.
```

Quando "tentando inserir..." aparece mas a linha `>> inseriu` demora, o produtor ficou bloqueado esperando o consumidor liberar espaco.

> **Por que funciona?** O produtor e mais rapido que o consumidor. Ele enche o buffer rapidamente e o `sem_wait(&espacosLivres)` bloqueia ele automaticamente quando `espacosLivres` chega em 0. O SO suspende o produtor sem gastar CPU em loop. Quando o consumidor retira um item e chama `sem_post(&espacosLivres)`, o SO acorda o produtor. Os semaforos coordenam os dois automaticamente.

---

## Experimentos extras

**A: Tirar o sched_yield da Etapa 1**
Abra `01_condicao_corrida.c`, apague a linha `sched_yield();`, recompile e rode. Em maquinas com mais de 1 nucleo o erro ainda aparece. Em VM de 1 nucleo talvez nao. Por que?

**B: Buffer menor na Etapa 3**
Em `03_produtor_consumidor_semaforos.c`, mude `TAMANHO_BUFFER` de 3 para 1. Recompile e rode. O produtor bloqueia com mais frequencia?

**C: Inverter as velocidades na Etapa 3**
No mesmo arquivo, mude `usleep(60000)` do produtor para `usleep(200000)` e `usleep(180000)` do consumidor para `usleep(30000)`. Agora quem fica bloqueado esperando o outro?
