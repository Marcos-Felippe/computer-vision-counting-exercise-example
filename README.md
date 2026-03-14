# AI Exercise Tracker — Arquitetura de Visão Computacional em Tempo Real

Este projeto implementa um contador do exercício cadeira extensora utilizando visão computacional com MediaPipe Pose Landmarker.

A aplicação detecta o movimento da perna e conta repetições com base no ângulo do joelho.

Para melhorar desempenho e reduzir atraso, o sistema utiliza uma arquitetura multithread.

<br/>

### Bibliotecas utilizadas:

| Biblioteca | Função                          |
| ---------- | ------------------------------- |
| OpenCV     | captura de vídeo e renderização |
| NumPy      | cálculos matemáticos            |
| MediaPipe  | detecção de pose humana         |
| threading  | execução paralela               |
| queue      | comunicação entre threads       |
| time       | controle de tempo e timestamps  |

<br/>

### Modelo utilizado:

<strong>pose_landmarker_full.task</strong>

O modelo Pose Landmarker detecta 33 pontos do corpo humano.

<br/>

### Landmarks utilizados:

O modelo escolhido detecta 33 landmarks corporais.

Neste projeto usamos:

| Landmark          | Índice |
| ----------------- | ------ |
| Quadril direito   | 24     |
| Joelho direito    | 26     |
| Tornozelo direito | 28     |

Esses pontos são usados para calcular o ângulo da perna.

<br/>

### Lógica de Contagem de Exercício:
```bash
if angle < 90:
    stage="down"

if angle>160 and stage=="down":
    stage="up"
    reps+=1
```

A repetição é contada quando: perna dobrada → perna estendida

<br/>

### Filas de Comunicação entre Threads:
```bash
frame_queue = queue.Queue(maxsize=1)
result_queue = queue.Queue(maxsize=1)
```
Essas filas permitem que as threads compartilhem dados com segurança.

maxsize=1 evita atraso acumulado, pois apenas o frame mais recente é processado.

<br/>

### Threads:

| Thread            | Função |
| -------------------------- | --------------------------------------------- |
| Thread de Captura de Vídeo | Responsável por capturar frames da webcam     |
| Thread de Inferência de IA | Executa o modelo MediaPipe para detectar pose |
| Thread de Visualização     | Mostra o vídeo processado                     |

