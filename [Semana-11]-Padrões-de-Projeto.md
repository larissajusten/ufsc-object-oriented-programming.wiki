## Padrões de projeto
- Protótipos de soluções
- Modelados como abstrações/templates
- Não utilizar padrões leva ao que chamamos [Big Ball of Mud](https://en.wikipedia.org/wiki/Big_ball_of_mud)

### A Bíblia
- Padrões de Projeto — Soluções Reutilizáveis de Software Orientado a Objetos
- Gang of Four (GoF) - Eric, John, Ralph, Richard
- 23 padrões que resolvem problemas de projeto orientado a objetos

### Por que devo aprender Padrões de Projeto?
- Soluções já consolidadas para problemas recorrentes
- Linguagem comum entre desenvolvedores para buscar uma solução


### Classes de Padrões
`Padrões criacionais`: fornecem _mecanismos de criação de objetos_ de forma a facilitar a flexibilidade e reutilização do código <br>
`Padrões estruturais`: explicam _como montar classes_ para facilmente estender suas funcionalidades <br>
`Padrões comportamentais`: cuidam da _comunicação eficiente_ e da _definição de responsabilidades_ entre objetos <br>

- [Design patterns cheat sheet](https://i.pinimg.com/originals/29/ec/4c/29ec4c10f100fdd0794378038019845f.png)

---

<details><summary>Padrões Criacionais</summary>
<p>

- mecanismos de **criação de objetos** que permitem `reusar` e `estender` esse código facilmente

#### Singleton

`Propósito` - garantir que uma classe tenha apenas uma instância e de acesso global <br>
`Motivação` - acessos a um recurso compartilhado (Base de Dados/Arquivo) em diferentes partes do sistema <br>

| Prós | Contras |
| --- | --- |
| Ponto de acesso global | Estado global normalmente não é desejado |
| Garantia de única instância | Alto acoplamento entre Singleton e clientes |
| Permite Lazy initialization | Dificultam teste unitário |

#### Factory
`Propósito` - Criar objetos na superclasse, mas alterar objetos nas subclasses  <br>
`Motivação` - Precisamos muitas vezes criar um novo componente que serve as mesmas funcionalidades de forma diferente <br>

| Prós | Contras |
| --- | --- |
| Baixo acoplamento entre criador e produtos concretos | Aumenta a complexidade, pois exige criação de novas classes e interfaces |
| **SRP** ([single-responsibility principle](https://en.wikipedia.org/wiki/Single-responsibility_principle)): criação do produto separada da lógica de negócio | - |
| **OCP** ([open–closed principle](https://pt.wikipedia.org/wiki/Princ%C3%ADpio_do_aberto/fechado)): permite estender as funcionalidades de produtos sem quebrar aplicações clientes existentes | - |

#### Abstract Factory
`Propósito` - Produzir famílias de objetos relacionados sem ter que especificar classes concretas <br>
`Motivação` - Você possui diferentes fábricas, cada uma fabrica uma família de produtos comuns e você precisa de uma interface com todos os fabricantes <br>

| Prós | Contras |
| --- | --- |
| Intercomunicação garantida graças às interfaces dos produtos | Aumenta a complexidade, pois exige criação de novas classes e interfaces |
| Baixo acoplamento entre criador e produtos concretos | - |
| **SRP** ([single-responsibility principle](https://en.wikipedia.org/wiki/Single-responsibility_principle)): criação do produto separada da lógica de negócio | - |
| **OCP** ([open–closed principle](https://pt.wikipedia.org/wiki/Princ%C3%ADpio_do_aberto/fechado)): permite estender as funcionalidades de produtos sem quebrar aplicações clientes existentes | - |

</p>
</details>


<details><summary>Padrões Estruturais</summary>
<p>

- Facilitam a comunicação entre entidades através de estruturas bem definidas que mantêm o código flexível e eficiente <br>

#### Adapter
`Propósito` - adaptar interfaces incompatíveis para que duas entidades se comuniquem <br>
`Motivação` - muitas vezes temos aplicações que trabalham com dados em formatos distintos para atingir um propósito maior <br>

> Wrapper methods são exemplos clássicos de adaptadores

| Prós | Contras |
| --- | --- |
| **SRP** ([single-responsibility principle](https://en.wikipedia.org/wiki/Single-responsibility_principle)): criação do produto separada da lógica de negócio |  Aumenta a complexidade, pois exige criação de novas classes e interfaces |
| **OCP** ([open–closed principle](https://pt.wikipedia.org/wiki/Princ%C3%ADpio_do_aberto/fechado)): permite estender as funcionalidades de produtos sem quebrar aplicações clientes existentes | - |

#### Facade
`Propósito` - prover uma interface simplificada para uma biblioteca, framework, ou qualquer conjunto mais complexo de classes <br>
`Motivação` - Quando encomendamos um produto, os operadores de venda são uma fachada para uma multitude de operações que acontecem para executar o pedido <br>

| Prós | Contras |
| --- | --- |
| Isola a implementação de subsistemas com implementações complexas | Uma facade por acabar se tornando um god object com alto acoplamento a todas as classes da aplicação |

#### Bridge
`Propósito` - permite comunicar duas hierarquias de classes relacionadas (que podem se desenvolver de forma independente) <br>
`Motivação` - Digamos que temos duas classes: forma e cor. Queremos adicionar cor a cada forma, mas não queremos ter que criar um objeto especializado para cada combinação <br>

| Prós | Contras |
| --- | --- |
| Podemos criar classes independentes | Podemos complicar o código, especialmente aplicando bridge em uma classe com alta coesão |
| O código cliente trabalha com abstrações de alto nível | - |
| SRP: lógica de alto nível na abstração e detalhes na implementação concreta | - |
| OCP: Novas abstrações e implementações podem ser adicionadas de forma independente | - |

</p>
</details>



<details><summary>Padrões Comportamentais</summary>
<p>

- Identificam formas de interação recorrentes entre objetos, aumentando a flexibilidade do sistema ao serem aplicados

#### Observer
`Propósito` - permite definir um mecanismo de subscrição para notificar múltiplos objetos sobre qualquer evento que acontece no objeto sendo observado <br>
`Motivação` - queremos notificar vários objetos, mas não todos. Para isso, precisamos de um sistema de inscrição (subscribers) <br>

| Prós | Contras |
| --- | --- |
| Podemos criar relações entre objetos em tempo de execução |  - |
| OCP: podemos introduzir novas classes SUB sem alterar o código do da classe PUB |  Classes SUB são notificadas em ordem aleatória |


#### Strategy
`Propósito` - permite definir uma família de algoritmos, colocá-los em uma classe separada e tornar seus objetos intercambiáveis <br>
`Motivação` - Muitas vezes o mesmo conjunto de métodos é feito de forma diferente entre classes semelhantes <br>

| Prós | Contras |
| --- | --- |
| Podemos mudar o algoritmo executado em um objeto em tempo de execução | Clientes devem estar cientes das diferenças entre as estratégias para saber qual deve ser aplicada |
| Podemos isolar os detalhes de  implementação do cliente | - |
| Facilita Composition over Inheritance | - |
| OCP: podemos adicionar novas estratégias sem ter que mudar o contexto | - |

#### Template
`Propósito` - definir esqueletos de implementações na superclasse, permitindo que as subclasses sobrescrevam passos específicos sem mudar a estrutura <br>
`Motivação` - muitas vezes temos rotinas que apresentam muita similaridade estrutural, mudando somente alguns passos <br>

| Prós | Contras |
| --- | --- |
| Podemos deixar classes especializadas sobrescrever somente partes de um algoritmos maior, reduzindo acoplamento | Possível violação do LSP se alguma subclasse não implementar um dos métodos esperados |
| Podemos subir códigos duplicados para a superclasse | Não escala bem à medida que mais passos são adicionados ao template |

</p>
</details>