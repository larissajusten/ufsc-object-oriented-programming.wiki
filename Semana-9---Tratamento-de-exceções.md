## Erros em desenvolvimento de SW
- Erros de **compilação**
- Erros de **implementação** (em tempo de execução)
- Erros de **execução** por `falta de recursos` (em tempo de execução)
- Erros de **execução** por `condições excepcionais` (em tempo de execução)

### Exceções
- Condições anômalas ou excepcionais
- Em tempo de execução
- Exigem tratamento especial
- _Exemplos:_
  - Divisão por 0
  - Input invalido
  - Index out of range

`Exceções `**`x`**` Erros` <br>
- _Erros_: situações impossíveis de recuperar a execução (e.g.: OutOfMemory)
- _Exceções_: problemas recuperáveis/tratáveis (e.g.: recurso não encontrado)

> Exceções são um tipo de interrupção de software
![image](https://user-images.githubusercontent.com/37697016/153765294-876703b5-f305-40e4-8f27-83a5fe81ff7c.png)

### Exceções não tratadas - **Uncaught Exceptions**
- Tratadas por uma rotina padrão definida pela linguagem
- Rotinas padrão terminam a execução do programa

## Programação Defensiva
`Porque?`
- Exceções não tratadas geram **falhas de segurança**
- Prejudicam a **experiência do usuário**

`Como?`
- Testes constantes
- Tratamento de exceções

### Class hierarchy for Python's built-in exception types
![image](https://user-images.githubusercontent.com/37697016/153766558-266abc87-4811-4f06-9616-c794db606423.png)

[Image ref](https://docs.python.org/3/library/exceptions.html#exception-hierarchy)