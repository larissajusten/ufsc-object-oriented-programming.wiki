## Padrões de Arquitetura de SW
`Porque usar um padrão?`
-> Definir uma estrutura que suporte para o crescimento de um sistema

`Garantir alguns princípios:`
-> **Alta** coesão
-> **Baixo** acoplamento
-> **Separação** de responsabilidades

---

### [Arquitetura em Camadas](https://www.oreilly.com/library/view/software-architecture-patterns/9781491971437/ch01.html) (layered architecture pattern/n-tier architecture pattern)
- Padrão em Java EE
- Separação de responsabilidades
- Cada camada tem sua responsabilidade

| Prós                 | Contras                         |
| -------------------- | ------------------------------- |
| Fácil de implementar | Não é feita para escalabilidade |
| Separação de responsabilidade | Testes envolvendo mais de um componente são mais complexos |
| Fácil de testar unidades isoladas | O fluxo de dados pode trazer gargalos de desempenho |

**Camadas:**
> **Apresentação**: interfaces <br>
**Negócio**: lógica de programa <br>
**Persistência**: mapeamento objeto-entidade <br>
**DB**: rotinas de acesso e manipulação dos  dados <br>
![Layered architecture example](https://user-images.githubusercontent.com/37697016/153952632-295ddc32-7730-4e49-b5eb-c000d12a586b.png)

---

### [Arquitetura orientada a eventos](https://www.linkedin.com/pulse/software-architecture-patterns-event-driven-priyal-walpita)
- Para sistemas distribuídos
- Processamento **assíncrono**
- Componente => responsável => tratar um evento
- Lógica de negócio nos **Processadores de Evento**

| Prós                 | Contras                         |
| -------------------- | ------------------------------- |
| Fácil de adicionar funcionalidades | Assincronismo dificulta testes |
| Separação de responsabilidade | Desenvolvimento mais complicado também pelo assincronismo e pela necessidade de tratamento de erros (processos que não respondem) |
| Desempenho elevado pois processos podem executar em paralelo | - |

![image](https://user-images.githubusercontent.com/37697016/153955871-915cb31f-422e-4d7b-974b-bc68a066f1d0.png)

---
<details><summary><strong>Arquitetura em Camadas x Arquitetura orientada a eventos</strong></summary>
<p>

| Critério | Multicamadas | Baseada em Eventos |
| -------- | ------------ | ------------ |
| Testabilidade | ✅  | ⛔ |
| Desempenho | ⛔ | ✅ |
| Escalabilidade | ⛔ | ✅ |
| Desenvolvimento | ✅ | ⛔ |

</p>
</details>

---

### Arquitetura MVC (Model, View, Controller)
- O padrão da Web
- Clara separação de responsabilidades

| Prós                 | Contras                         |
| -------------------- | ------------------------------- |
| Relativamente simples que funciona bem para **sistemas pequenos** | Não é feito para escalabilidade |
| Separação de **responsabilidade** relativamente **fácil de manter** (Alta coesão) | Alto acoplamento entre o Modelo e as demais classes |
| Mesmo modelo pode ter várias Views | Comunicação entre dados normalmente não consegue seguir a arquitetura padrão |
| Arquitetura padrão em vários frameworks | - |

> **Modelo**: contém as _principais funcionalidades_. Também pode conter manipulação dos dados <br>
**Visão**: responsável pela apresentação da aplicação (_layout_, cores, estilos etc) <br>
**Controle**: classe que serve como _intermediador_ entre o usuário e o Modelo. Em algumas versões de MVC, o Controle também serve de interface entre Modelo e Visão <br>
![image](https://user-images.githubusercontent.com/37697016/153964667-1f80731e-a5f4-4b57-889f-15481bdcdbcc.png)

![image](https://user-images.githubusercontent.com/37697016/153966746-3f8dab48-8ce6-4dbf-bb13-9a392a0a1982.png)
