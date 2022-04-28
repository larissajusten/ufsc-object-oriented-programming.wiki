### Polimorfismo
- Polimorfismo == múltiplas formas = **Objetos e operações podem assumir múltiplas formas**
- flexibilidade, extensibilidade e manutenibilidade, evitar replicação...

> “Polimorfismo é uma condição que existe
> quando a tipagem dinâmica e a herança
> interagem. Um único nome/identificador pode
> representar múltiplas classes relacionadas a
> uma mesma superclasse.” [Booch, 2007]

### Amarração (binding)
- Tipagem: 
  - forte x fraca: consistência de tipos = "10"+5 (error)
  - estática x dinâmica: momento no qual tipos são amarrados a variáveis
    - **estática** → compilação → early binding (Sobrecarga/**Overload**)
    - **dinâmica** → execução → late binding (Sobreposição/**Override**)

`Amarração Tardia`(late binding)
- Permite com que as **aplicações invoquem métodos** especializados a partir de uma **classe base comum**
- Maior _flexibilidade_ para a escrita de _código reutilizável_
- Em **Java** amarração tardia por padrão, mudando isso através da palavra-chave **final**

![override-overload-java](https://github.com/larissajusten/ufsc-object-oriented-programming/blob/f5572c62c258a42488b286d47e9ad8e68b0f9c02/semana-05/wiki-images/override-overload-java.png)

- **Desvantagem**: menor `eficiência computacional em C++`, há cerca de 15% de custo extra na chamada do método

`Amarração Estática`(early binding)
- Em C++ os **métodos são estaticamente amarrados** por default (independente do tipo do objeto)
- Algumas linguagens deixam o programador decidir
---

### Exemplos:

**- Sobrecarga:**

![overloading](https://github.com/larissajusten/ufsc-object-oriented-programming/blob/f5572c62c258a42488b286d47e9ad8e68b0f9c02/semana-05/wiki-images/sobrecarga.png)


**- Funções python:**

![funcoes-python](https://github.com/larissajusten/ufsc-object-oriented-programming/blob/f5572c62c258a42488b286d47e9ad8e68b0f9c02/semana-05/wiki-images/funcoes-python.png)


**- Operações python:**

![operacoes-python](https://github.com/larissajusten/ufsc-object-oriented-programming/blob/f5572c62c258a42488b286d47e9ad8e68b0f9c02/semana-05/wiki-images/operacoes-python.png)


**- Duck typing:**

![duck-typing-1](https://github.com/larissajusten/ufsc-object-oriented-programming/blob/f5572c62c258a42488b286d47e9ad8e68b0f9c02/semana-05/wiki-images/duck-typing.png)
![duck-typing-2](https://github.com/larissajusten/ufsc-object-oriented-programming/blob/f5572c62c258a42488b286d47e9ad8e68b0f9c02/semana-05/wiki-images/duck-typing-2.png)


---
### Herança Múltipla
- Classe que herda mais de uma superclasse

![heranca-multipla-animal](https://github.com/larissajusten/ufsc-object-oriented-programming/blob/f5572c62c258a42488b286d47e9ad8e68b0f9c02/semana-05/wiki-images/heranca-multipla.png)

> Se um método da superclasse Animal é redefinido nas subclasses (mamífero e voador), qual método o objeto Morcego irá usar? (`problema do diamante`) <br/>

**Opções para resolver:**
1. Solução Python: definir na ordem da herança múltipla (Python) - (ver jupyter notebook)
2. Solução c++: programador define
  a. amarração dinâmica (virtual)
3. Proíbe-se o uso - ambíguo (Java interfaces)

## Resumo: Polimorfismo
- Um dos pilares da orientação a objetos
- Definição de múltiplas formas para objetos e operações - flexibilidade e extensibilidade
- Amarração estática e dinâmica (early x late)
- Herança múltipla - _problema do diamante_
  - Diferentes soluções