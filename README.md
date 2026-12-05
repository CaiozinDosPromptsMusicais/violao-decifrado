# 🎸 Violão Decifrado

App web interativo para aprender teoria musical aplicada ao violão: acordes, escalas, campo harmônico, ritmo e percepção. Tudo com som e com desenhos do braço do instrumento.

O projeto inteiro é **um único arquivo HTML**, sem frameworks e sem bibliotecas externas. Abre direto no navegador, sem instalação nem servidor.

![Tela do Dicionário de acordes: Dó maior no braço do violão, com fundamental, notas do acorde e notas de passagem](docs/app.png)

## 🎯 O problema

Material de teoria musical costuma separar a explicação do instrumento: o aluno lê sobre "campo harmônico" ou "modos gregos" e não sabe onde aquilo fica no braço nem como soa. O Violão Decifrado junta as duas coisas. Cada conceito vem com o desenho no violão e um botão para ouvir.

O conteúdo segue uma trilha de estudo em três níveis (🌱 iniciante, 🌿 intermediário, 🌳 avançado), então serve tanto para quem nunca leu uma cifra quanto para quem já estuda harmonia.

## ✨ Funcionalidades

| Área | O que faz |
|---|---|
| **Fundamentos** | Notas, tom e semitom, leitura de cifra, diagrama e tablatura, intervalos, formação de acordes, figuras rítmicas, síncope, forma musical, notas-guia e modulação, com quiz de notas no braço |
| **Dicionário de acordes** | Qualquer acorde em qualquer tom, com várias formas no braço, visualização por nota ou por grau, progressões sugeridas e um looper |
| **Monte acordes no violão** | Você marca as casas no braço e o app **identifica o acorde montado**. Inclui inversões e sistema CAGED |
| **Tons e formas** | Ciclo das quintas interativo com armaduras e relativos, além do blues de 12 compassos |
| **Descobrir o tom** | Você cantarola uma música no microfone, o app **detecta as notas e sugere o tom**, o campo harmônico e as escalas que encaixam |
| **Campo harmônico** | Campos maiores, menores e modais, em tríades ou tétrades. Tem progressões prontas, biblioteca do básico ao avançado, construtor de progressões com batida e BPM, e uma seção "além do campo" (dominantes secundários, empréstimos modais) |
| **Escalas** | Maior, menores, pentatônicas, blues, modos gregos e escalas de jazz, com posições no braço, solos em loop e melodias para treinar |
| **Ritmos e batidas** | Batidas por estilo com grade de tempos, tocadas sobre a progressão e o tom escolhidos |
| **Metrônomo** | De 30 a 240 bpm, compassos 2/4, 3/4, 4/4 e 6/8, e tap tempo |
| **Treino de ouvido** | Exercícios de intervalos, acordes, escalas e graus do campo, em três níveis, com placar e músicas de referência |
| **Glossário** | Todos os termos do app em linguagem simples, com busca |

## 🚀 Como usar

1. Acesse o site: **https://caiozindospromptsmusicais.github.io/violao-decifrado/**
2. Funciona em qualquer navegador moderno (Chrome, Edge, Firefox ou Safari), no computador e no celular.
3. Pronto. Não há instalação nem cadastro.

> Na aba **Descobrir o tom**, o navegador vai pedir permissão para usar o microfone.

## 🛠 Tecnologias

- **HTML, CSS e JavaScript puro**: nenhum framework e nenhuma biblioteca de código. De fora vêm só fontes: Sora e Manrope (Google Fonts), a fonte do LaTeX (via KaTeX) para ♯ ♭ ♮ e a Noto Music para os outros símbolos de partitura.
- **Ícones [Lucide](https://lucide.dev) e [Simple Icons](https://simpleicons.org)**, embutidos no próprio arquivo como máscaras CSS, sem emojis.
- **Web Audio API**: todo o som (acordes, arpejos, batidas, metrônomo, melodias) é **sintetizado em tempo real** no navegador, sem nenhum arquivo de áudio.
- **SVG gerado por código**: o braço do violão, os diagramas de acorde e o ciclo das quintas são desenhados dinamicamente conforme o tom e o tipo escolhidos.
- **Captura de áudio pelo microfone** (`getUserMedia`) para detectar a altura das notas cantadas e estimar o tom.
- **Teoria musical modelada em código**: acordes, escalas e campos harmônicos são calculados a partir de intervalos, não de tabelas fixas, então funcionam em qualquer um dos 12 tons e com a grafia correta (♯ ou ♭) de cada tonalidade.
- **localStorage** para guardar o progresso na trilha de estudo e o recorde do treino de ouvido.
- **Layout responsivo**, que funciona no celular e no computador.

## ©️ Licença

© 2026 CaiozinDosPromptsMusicais. **Todos os direitos reservados.**

O código está visível aqui, mas **não é livre**: é proibido copiar, modificar, redistribuir, republicar ou usar este projeto (ou partes dele) em outros sites, apps ou produtos sem autorização por escrito do autor. Usar o site para estudar é livre e gratuito. Detalhes no arquivo [LICENSE](LICENSE).
