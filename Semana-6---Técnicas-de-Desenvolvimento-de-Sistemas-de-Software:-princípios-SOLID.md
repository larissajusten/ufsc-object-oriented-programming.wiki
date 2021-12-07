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

#### Single Responsibility
- módulo <-> classe <-> função: responsabilidade sobre uma **única** funcionalidade
- `“Uma classe deve ter somente um motivo para mudar”`
- princípio baseado na **coesão**
- **Junte** coisas que mudam pelas **mesmas razões**
- **Separe** as coisas que mudam por razões diferentes

#### Open-closed
- 