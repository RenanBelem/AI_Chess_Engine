# ♟️ Motor de Xadrez com IA em Python

Este projeto implementa um jogo de xadrez funcional onde o usuário pode jogar contra uma Inteligência Artificial. A IA utiliza o algoritmo **Minimax** com **Poda Alfa-Beta** para decidir seus movimentos, avaliando o tabuleiro com base em material e tabelas de posição de peças.

## 👥 Autores

  * **Gabriel Maron**
  * **Henrique Conceição**
  * **Renan Belem**

## 🚀 Funcionalidades

  * **Jogue contra a IA:** O usuário pode escolher jogar com as peças Brancas ('B') ou Pretas ('P').
  * **Algoritmo de Decisão:** A IA utiliza o algoritmo *Minimax* com *Poda Alfa-Beta* para calcular as melhores jogadas até uma profundidade de 3 movimentos.
  * **Avaliação de Tabuleiro:**
      * **Material:** Contagem de pontos baseada nas peças (Peão: 100, Cavalo: 320, Bispo: 330, Torre: 500, Rainha: 900).
      * **Posicional:** Utiliza *Piece-Square Tables* (Tabelas de Casa-Peça) para incentivar o posicionamento estratégico (ex: cavalos no centro, peões avançando, rei seguro).
  * **Detecção de Fim de Jogo:** Reconhece Xeque-mate, Afogamento (Stalemate) e empate por material insuficiente.
  * **Visualização:** Exibe o tabuleiro graficamente (SVG) quando executado em notebooks (Jupyter/Colab).

## 🛠️ Pré-requisitos

Para executar este projeto, você precisará ter o Python instalado e a biblioteca `chess`.

### Instalação da dependência

Execute o seguinte comando no seu terminal ou célula do notebook:

```bash
pip install chess
```

## ▶️ Como Executar

1.  Abra o arquivo `Xadrez.ipynb` em um ambiente Jupyter Notebook ou Google Colab.
2.  Execute todas as células para carregar as funções e bibliotecas.
3.  O jogo iniciará automaticamente na função `main()`.

## 🎮 Como Jogar

### 1\. Escolha a Cor

Ao iniciar, o jogo perguntará qual cor você deseja controlar:

  * Digite **`B`** para jogar com as **Brancas**.
  * Digite **`P`** para jogar com as **Pretas**.

### 2\. Realizando Movimentos

O jogo utiliza a **Notação UCI (Universal Chess Interface)** para a entrada de movimentos. Você deve indicar a **casa de origem** e a **casa de destino**.

  * **Exemplos:**
      * Mover peão do rei duas casas: Digite `e2e4`
      * Mover cavalo: Digite `g1f3`
      * Promoção de peão: Digite `a7a8q` (para promover para Rainha)

### 3\. Sair do Jogo

Para encerrar a partida a qualquer momento, digite `sair` quando for solicitado o seu movimento.

## 🧠 Estrutura do Código

  * **`tabuleiroOk()`**: Função heurística que calcula a pontuação atual do tabuleiro (Material + Posição).
  * **`alfabeta(...)`**: Implementação recursiva do algoritmo Minimax com poda para otimizar a árvore de busca.
  * **`escolhaMovimento(profundidade)`**: Função raiz que itera sobre os movimentos legais e escolhe o melhor para a IA.
  * **Tabelas (ex: `peaoTBL`, `cavaloTBL`)**: Matrizes que definem bônus ou penalidades dependendo de onde a peça está no tabuleiro (ex: peões no centro valem mais).

-----

*Projeto desenvolvido para fins educacionais sobre Inteligência Artificial e Teoria dos Jogos.*
