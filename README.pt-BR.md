[English](README.md) · **Português**

# PSPD

**Meus laboratórios de uma disciplina de programação paralela e distribuída: Sun RPC, MPI e OpenMP em C.**

![Status: concluído](https://img.shields.io/badge/status-conclu%C3%ADdo-16a34a)
![Universidade: UnB · PSPD · 2022](https://img.shields.io/badge/universidade-UnB%20%C2%B7%20PSPD%20%C2%B7%202022-003366)

## Objetivo

Este repositório reúne os laboratórios e exercícios que fiz na Universidade de Brasília (UnB), Engenharia de Software, na disciplina *Programação de Sistemas Paralelos e Distribuídos*, no segundo semestre de 2022 (de novembro de 2022 a fevereiro de 2023). Cada laboratório explora um jeito de dividir o trabalho entre processos ou threads: chamadas de procedimento remoto, troca de mensagens e memória compartilhada.

## O que ele faz

### Aquecimento: exercícios de MPI (`mpi01.c` a `mpi03.c`)

Exercícios curtos de comunicação ponto a ponto com `MPI_Send` e `MPI_Recv`:

- `mpi01.c`: cada processo imprime seu PID e seu rank; os escravos enviam `I'm alive!` para o mestre.
- `mpi02.c`: o mestre envia um valor diferente (`10 * rank`) para cada escravo.
- `mpi03.c`: os escravos somam 2 ao valor e devolvem, e o mestre imprime o que recebe.

### Lab 1: contador de palavras com RPC (`1-LabRPC/`)

Um programa cliente/servidor feito com **Sun RPC** e `rpcgen`. A interface em `contador.x` define um único procedimento remoto, `GET_WORDS_QUANTITY`, que recebe um texto e uma palavra.

1. O cliente pede o nome de um arquivo e uma palavra, lê o arquivo e chama o servidor.
2. O servidor conta o total de palavras do texto e quantas vezes a palavra aparece.
3. O cliente imprime os dois números.

Os stubs, o código XDR e o Makefile foram gerados pelo `rpcgen`; a lógica eu escrevi em `contador_client.c` e `contador_server.c`.

### Lab 2: soma de vetores com MPI (`2-LabMPI/`)

Uma versão mestre/escravo da soma de dois vetores de 16 posições. O mestre divide os dois vetores em blocos de 4, envia um par de blocos para cada um dos 4 escravos, junta as somas parciais e imprime o vetor resultado. Foi escrito para exatamente 5 processos (1 mestre + 4 escravos).

### Lab 5: conjunto de Julia com MPI e OpenMP (`5-LapOpenMPI/`)

Três versões de um programa que desenha um fractal do conjunto de Julia em uma imagem BMP de `N` linhas por `2N` colunas, para comparar estratégias de paralelismo:

- `fractalmpiserial.c`: processos MPI calculam faixas horizontais, o `MPI_Gather` leva tudo para o rank 0, e o rank 0 grava o arquivo.
- `fractalmpi_io.c`: o mesmo cálculo, mas cada processo grava a própria faixa com **MPI-IO** (`MPI_File_set_view` + `MPI_File_write_all`).
- `fractal-omp.c`: um único processo com o laço de linhas paralelizado por `#pragma omp parallel for`.

O `ordena_vetor.c` é um exercício separado de OpenMP: mede o tempo de um selection sort paralelizado contra o `qsort` em um vetor aleatório e confere se os dois resultados batem.

Medi as três versões do fractal com `time` em 1.000 e 10.000 linhas e registrei os resultados na [tabela de comparação (PDF)](5-LapOpenMPI/Tabela%20de%20Compara%C3%A7%C3%A3o%20de%20Desempenho.pdf). Com 4 processos/threads e 10.000 linhas, a versão com MPI-IO foi a mais rápida (cerca de 22 s), seguida da versão MPI com um único processo gravando (cerca de 26 s) e do OpenMP (cerca de 39 s).

## O que aprendi

- **RPC:** descrever uma interface em XDR (`contador.x`) e deixar o `rpcgen` gerar o stub do cliente, o esqueleto do servidor e o código de serialização.
- **Troca de mensagens:** o padrão mestre/escravo com `MPI_Send`/`MPI_Recv`, e depois as operações coletivas `MPI_Bcast` e `MPI_Gather`.
- **E/S paralela:** com MPI-IO, cada processo grava no seu próprio offset de um arquivo compartilhado, em vez de mandar tudo para um único processo gravar.
- **Memória compartilhada:** paralelizar um laço com um único pragma do OpenMP, e como é fácil compartilhar estado entre threads sem querer.
- **Medir:** comparar versões com tempos reais em mais de um tamanho de entrada, em vez de supor qual é mais rápida.

## Olhando para trás

- As duas versões MPI do fractal gravam a faixa de cada processo a partir do **número da linha** e não do **offset em bytes** (`local_i = start` em `fill_array`). A saída que está no repositório mostra isso: as faixas de [`out_julia_serial_mpi.bmp`](5-LapOpenMPI/out_julia_serial_mpi.bmp) aparecem deslocadas e com as cores trocadas, e na versão com MPI-IO os processos que não são o rank 0 gravam a partir de um buffer que só foi alocado no rank 0, então [`out_julia_serial_mpi_io.bmp`](5-LapOpenMPI/out_julia_serial_mpi_io.bmp) é quase todo ruído. Ou seja, o tempo do MPI-IO na tabela mede uma saída quebrada. Hoje eu conferiria a imagem antes de medir qualquer coisa.
- No `fractal-omp.c`, o índice de escrita `local_i` e o buffer `rgb` são compartilhados por todas as threads, o que é uma condição de corrida. O `ordena_vetor.c` tem o mesmo problema com `min` e `tmp`, e as iterações externas do selection sort dependem umas das outras de qualquer jeito. Cada thread precisa das próprias variáveis, e uma ordenação precisa de um algoritmo que se divida em partes independentes, como o merge sort.
- No Lab 2, o mestre recebe com `MPI_ANY_SOURCE` mas posiciona cada resultado pela ordem do laço, e não pelo rank de quem enviou, então os blocos podem cair na posição errada. O programa também nunca chama `MPI_Finalize`.

## Stack

C · Sun RPC (`rpcgen`, libtirpc) · MPI · MPI-IO · OpenMP

## Rodando localmente

É preciso Linux com uma implementação de MPI (`mpicc`/`mpirun`) e o GCC com OpenMP. O laboratório de RPC também precisa da `libtirpc` e do `rpcbind`.

**Exercícios de aquecimento**

```bash
mpicc mpi03.c -o mpi03
mpirun -np 4 ./mpi03
```

**Lab 1: RPC**

```bash
cd 1-LabRPC
make
./contador_server &
./contador_client localhost
```

O cliente pede um arquivo de texto (por exemplo `texto.txt`) e a palavra que será contada.

**Lab 2: MPI**

```bash
cd 2-LabMPI
mpicc *.c -o labmpi
mpirun -np 5 ./labmpi
```

**Lab 5: MPI e OpenMP**

```bash
cd 5-LapOpenMPI
mpicc fractalmpiserial.c -o fractal_mpi -lm && mpirun -np 4 ./fractal_mpi 1000
mpicc fractalmpi_io.c -o fractal_mpi_io -lm && mpirun -np 4 ./fractal_mpi_io 1000
gcc -fopenmp fractal-omp.c -o fractal_omp -lm && ./fractal_omp 1000
gcc -fopenmp ordena_vetor.c -o ordena && ./ordena 10   # 10 x 10.000 elementos
```

O número depois de cada programa do fractal é o `N`, a altura da imagem em linhas.
