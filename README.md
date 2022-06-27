# 8 Rainhas

> Resolve o problema das 8 rainhas: posicionar todas no tabuleiro de xadrez sem que nenhuma ataque a outra.

| | |
|---|---|
| **Origem** | Faculdade (IFTM), disciplina de Inteligência Computacional |
| **Situação** | Concluído (2022) |
| **Tecnologias** | Java |

## Sobre o projeto

O problema das 8 rainhas é um clássico da computação: colocar oito rainhas num tabuleiro de 8 × 8 de modo que nenhuma esteja na mesma linha, coluna ou diagonal de outra. Existem mais de 4 bilhões de jeitos de pôr as oito no tabuleiro e só 92 são solução.

Em vez de testar tudo, este programa usa **subida de encosta** (*hill climbing*), uma técnica de busca local: parte de um tabuleiro qualquer e vai trocando por outro parecido e melhor, até não ter mais como melhorar.

## Como funciona

```mermaid
flowchart TD
    A[Sorteia uma rainha por coluna] --> B[Conta os pares que se atacam]
    B --> C[Testa mover cada rainha<br>para cada linha da coluna dela]
    C --> D{Achou vizinho melhor?}
    D -- sim --> B
    D -- empatou --> E[Move uma rainha ao acaso]
    E --> B
    D -- não --> F[Mostra o tabuleiro final]
```

- **Estado:** um vetor de 8 números. A posição é a coluna e o valor é a linha da rainha, então nunca há duas na mesma coluna.
- **Nota do tabuleiro:** a quantidade de pares de rainhas se atacando, olhando a linha e as quatro diagonais. Zero é a solução.
- **Vizinhos:** os 56 tabuleiros que se formam movendo uma única rainha dentro da própria coluna.
- **Empate:** quando o melhor vizinho tem a mesma nota, uma rainha é movida ao acaso, para a busca não ficar presa no mesmo lugar.

## Exemplo de saída

O programa mostra o tabuleiro sorteado (Estado Inicial) e o resultado (Estado Final). Um resultado possível:

```
-------------------------------------------------
+-----+-----+-----+-----+-----+-----+-----+-----+
|     |  R  |     |     |     |     |     |     |
+-----+-----+-----+-----+-----+-----+-----+-----+
|     |     |     |     |  R  |     |     |     |
+-----+-----+-----+-----+-----+-----+-----+-----+
|     |     |     |     |     |     |  R  |     |
+-----+-----+-----+-----+-----+-----+-----+-----+
|     |     |     |  R  |     |     |     |     |
+-----+-----+-----+-----+-----+-----+-----+-----+
|  R  |     |     |     |     |     |     |     |
+-----+-----+-----+-----+-----+-----+-----+-----+
|     |     |     |     |     |     |     |  R  |
+-----+-----+-----+-----+-----+-----+-----+-----+
|     |     |     |     |     |  R  |     |     |
+-----+-----+-----+-----+-----+-----+-----+-----+
|     |     |  R  |     |     |     |     |     |
+-----+-----+-----+-----+-----+-----+-----+-----+
```

## Estrutura do código

| Arquivo | O que faz |
|---|---|
| `Main.java` | Sorteia o tabuleiro, mostra o começo e chama a busca |
| `oitoRainhas.java` | O algoritmo |

| Método | O que faz |
|---|---|
| `geradorAleatorio` | Sorteia a posição inicial |
| `paresAtacando` | Conta os pares de rainhas que se atacam |
| `obtemVizinho` | Acha o melhor tabuleiro a um movimento de distância |
| `problemaDas8Rainhas` | Repete a busca até parar de melhorar |
| `imprimeTabuleiro` | Desenha o tabuleiro no terminal |

## Como rodar

**Precisa de:** Java (JDK) instalado.

```bash
javac -encoding UTF-8 -d bin src/oitoRainhas/*.java
java -cp bin oitoRainhas.Main
```

## Limitações

A subida de encosta não garante a solução: dependendo do sorteio, ela para num tabuleiro em que ainda há ataque e nenhum movimento sozinho melhora. É só rodar de novo, que o sorteio muda.

## Autor

Hugo Coelho · [GitHub](https://github.com/iProHugoo)
