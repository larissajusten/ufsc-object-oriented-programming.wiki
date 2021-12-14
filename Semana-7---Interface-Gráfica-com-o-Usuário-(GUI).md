### Elementos de um Sistema de Software
- **Modelo:** a forma como _representamos nosso problema_ e a _lógica para resolvê-lo_
- **Interface:** lida com a interação com o mundo externo
---
### Tipos de Interface
- Baseada em
  - controle: aplicação `dita` **que informação é necessária** e **quando ela deve ser recolhida**. <br/>
    _exemplo:_ interfaces baseadas em texto (command line interfaces - CLI)
  - eventos: a aplicação `espera` **algum evento acontecer** no ambiente. Quando o evento ocorre (**dispara**), a **aplicação responde** e espera o próximo

- Aplicações com uma **interface gráfica baseada em janelas** - Graphical User Interfaces ou GUIs - são comumente orientada a **eventos**
---
### WIMP
- **W**indow, **I**con, **M**enu, **P**ointing device
- Combinação mais conhecida de tecnologias e dispositivos em computadores pessoais <br/>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/14/Window_%28windowing_system%29.svg/1920px-Window_%28windowing_system%29.svg.png" data-canonical-src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/14/Window_%28windowing_system%29.svg/1920px-Window_%28windowing_system%29.svg.png" width="600" height="330" />

---
### Camadas de um Sistema com GUIs
`user` ↔ `GUI` ↔ _protocolos (X11)_ ↔ `display server` ↔ `kernel` ↔ `hw` <br/>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; ↕ <br/>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; `window manager` <br/>

---
### Game Dev #1 - Narrativa e Diegese
- **Narrativa:** `história` que o jogo conta. Todos os elementos do jogo devem trabalhar para reforçar a narrativa
- **Elementos diegéticos:** fazem `parte do universo` do jogo. Os personagens estão cientes que os elementos existem
- **Elementos não diegéticos:** estão `fora do universo` do jogo. São utilizados para dar feedback ao jogador

### Game Dev #2 - Por onde começo?
1. Parta da descrição do jogo
2. Tudo que tem estado ou comportamento é uma classe
3. Tudo que ocupa o espaço do jogo é uma classe
4. Barras de status/informações e elementos do tipo são classes
5. Detalhe essa descrição durante o desenvolvimento do jogo para gerar o manual de desenvolvimento
6. Busque por assets para não ter que desenhar tudo
7. Implemente um protótipo primeiro
8. Jogabilidade >>> Complexidade



