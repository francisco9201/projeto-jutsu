# Projeto Jutsu 🥷

Jogo de memória inspirado nos selos de mão do Naruto. O jogo mostra uma
sequência de selos e o jogador precisa repetir na mesma ordem. Ao completar
a sequência, o Naruto solta o jutsu correspondente ao último selo, animado
no palco, e a próxima rodada fica maior.

> 📚 O código do `index.html` é todo comentado em português, bloco a bloco,
> explicando o que cada parte do HTML, do CSS e do JavaScript faz — feito
> para estudar e entender o jogo inteiro lendo o arquivo.

## Como jogar

1. Clique em **Começar**.
2. Observe a sequência de selos que acende.
3. Repita a sequência clicando nos selos na mesma ordem.
4. Acerte a sequência inteira para o Naruto soltar o jutsu e avançar.
5. Errou? O jogo mostra até onde você chegou e dá para jogar de novo.

## Selos e jutsus

| Selo | Jutsu no palco |
|---|---|
| 🐭 Rato | 🌀 Rasengan — esfera de chakra girando na mão |
| 🐂 Boi | ⚡ Chidori — raios elétricos no avanço |
| 🐯 Tigre | 🔥 Bola de Fogo — esfera flamejante |
| 🐰 Coelho | 🐉 Dragão de Água — dragão atravessando o palco |
| 🐉 Dragão | 🥷 Clones das Sombras — mini-Narutos aparecendo |
| 🐍 Serpente | 🐸 Invocação — sapo gigante com o Naruto em cima |

## Como rodar

Não precisa instalar nada. É um único arquivo HTML com CSS e JavaScript
embutidos:

```bash
# opção 1: abrir direto no navegador
start index.html        # Windows
open index.html         # macOS
xdg-open index.html     # Linux

# opção 2: servidor local simples
python -m http.server 8000
# depois acesse http://localhost:8000
```

## Estrutura do projeto

```
projeto-jutsu/
├── index.html   # jogo completo: HTML + CSS + JavaScript
└── README.md    # este arquivo
```

### Dentro do `index.html`

| Parte | O que faz |
|---|---|
| `<style>` | Visual do jogo: palco, partículas de chakra, botões e animações |
| SVG do Naruto | Personagem desenhado em código, com poses por jutsu |
| `SEALS` | Selos de mão e o jutsu correspondente a cada um |
| `tone()` / `jingle()` | Sons do jogo com Web Audio API, sem arquivos de áudio |
| `jutsuSound()` | Som característico de cada jutsu |
| `playJutsu()` | Monta a animação do jutsu no palco |
| `showSequence()` | Mostra a sequência de selos da rodada |
| `onSealTap()` | Trata o clique do jogador e confere o acerto |
| `nextRound()` | Avança a rodada e aumenta a sequência |
| `startGame()` / `showGameOver()` | Início e fim de partida |

## Tecnologias

- HTML5
- CSS3 (animações e layout responsivo, funciona no celular)
- JavaScript puro (sem frameworks nem bibliotecas)
- SVG para o personagem
- Web Audio API para os sons

## Autor

Francisco Daicio Alves Maciel — [github.com/francisco9201](https://github.com/francisco9201)

Projeto criado como estudo de lógica de programação e manipulação do DOM.
