### Histórico da programação
- Programa armazenado em binário - arquitetura de Von Neumann.
- _Primeira geração_: Código de máquina (Machine code).
- _Segunda geração_: Linguagem de Montagem (Assembly).
- _Terceira Geração_: Linguagens de mais alto nível (Fortran, Cobol).
  - Dijkstra = programação estruturada.

### Paradigmas
- Modelo, padrão ou estilo de programação suportado por linguagens que agrupam certas características comuns.
- **Imperativo** (como): _sequência de comandos_ que manipula dados para produzir resultado.
  - Programação procedural: `conceito de chamadas a procedimento (rotinas, sub-rotinas, funções contendo conjuntos de instruções)`.
  - Programação orientada a objetos: `conjunto de objetos (dados e operações) interagindo`.
- **Declarativo** (o que): abordagem em que o programador define o que precisa ser feito.

**estruturada**: dados globais <-> procedimentos/funções/métodos `!=` **OO**: dados objeto <-> métodos do objeto

![Software steps as the area listen](https://i.pinimg.com/originals/fb/62/e4/fb62e4fb4fa60d5bd19a564c1a854eee.gif)

### Bad code
`Rígido` // `Frágil` // `Difícil de ler` // `Difícil de reusar` // `Redundante`

### Pilares POO
`Abstração` // `Encapsulamento` // `Herança` // `Polimorfismo` 

### Abstração
#### Classes
- Uma classe é a definição de um grupo de objetos com propriedades(atributos), comportamento(operações) e semântica comuns.
- Classes podem ser identificadas examinando-se os substantivos importantes do sistema a ser modelado.
- Nome em: **UpperCamelCase**.
- **Métrica de Coesão**: representa a relação existente entre as operações de uma determinada classe e de sua responsabilidade.
  - O objetivo é manter ALTA COESÃO: > coesão = melhor aplicação do Princípio da Responsabilidade Única (**SOLID**).

#### Atributos
- Atributos encapsulados devem iniciar com duplo underline “__”.
- Nome em: **snake_case**.

#### Coesão e Acoplamento 
`+`Coesão: quando um módulo possui um _único objetivo_, onde todas as partes do módulo estão alinhadas com este objetivo (medida interna). <br/>
`+`Acoplamento: _grau de dependência_ entre os módulos (medida externa). <br/>
`=` **alta coesão** com **baixo acoplamento**
