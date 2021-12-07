## Técnicas de desenvolvimento de código `limpo e reusável`: <br/>
**->** Continuos refactoring <br/>
**->** TDD (Test driven development) <br/>
**->** Design patterns <br/>
**->** S.O.L.I.D <br/>

### S.O.L.I.D
- `Single Responsibility`: uma classe deve ter uma **responsabilidade** (somente uma das mudanças nas especificações exigem mudanças na implementação)
- `Open-closed`: classes devem estar **abertas para extensão**, mas **fechadas para modificação**
- `Liskov Substitution`: classes devem ser **substituíveis** _de suas classes derivadas_ sem alterar a corretude do programa
- `Interface segregation`: interfaces específicas >> interfaces genéricas
- `Dependency Inversion`: ter **dependências em abstrações**, não em implementações concretas

#### Single Responsibility Principle (**SRP**)
- módulo <-> classe <-> função: responsabilidade sobre uma **única** funcionalidade
- `“Uma classe deve ter somente um motivo para mudar”`
- princípio baseado na **coesão**
- **Junte** coisas que mudam pelas **mesmas razões**
- **Separe** as coisas que mudam por razões diferentes

#### Open-closed Principle (**OCP**)
- **estender as funcionalidades** de uma classe **sem modificar sua implementação**
- classes estão **fechadas** `após compilação` e portanto podem ser facilmente reusadas
- continuam **abertas**, ja que outras classes podem utilizá-la como classe pai

#### Liskov Substitution Principle (**LSP**)
- `“Se S é um subtipo de T, então objetos do tipo T devem poder ser substituídos por objetos do tipo S, sem que as propriedades desejáveis do programa sejam alteradas”`
- _LSB é habilitador para OCP_

#### Interface Segregation Principle (**ISP**)
- Nenhum cliente deve ser forçado a **depender** de **métodos que não usa**
- interfaces complexas === baixa coesão
- Decomposição de interfaces complexas em menores (role interfaces)
- `--` criação de dependências desnecessárias

#### Dependency Inversion Principle
- dependência -> entre abstrações -> NÃO em implementações
- `“Abstrações não devem depender de detalhes, mas detalhes devem depender de abstrações”`





