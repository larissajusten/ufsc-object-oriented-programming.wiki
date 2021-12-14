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







