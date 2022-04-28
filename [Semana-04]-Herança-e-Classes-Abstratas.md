## Herança
- Evitar a replicação
- Aumentar a reusabilidade
- Facilitar a extensibilidade

### Benefícios e Características:
**Características**: <br/>
✖ Subclasse herda atributos e metódos <br/>
✖ Subclasse não tem acesso aos métodos/atributos privados <br/>
✖ Subclasse é um tipo da superclasse <br/>
✖ É possível criar novos atributos e métodos (especializar) e também redefinir: `sobreposição e sobrecarga` (_polimorfismo_) <br/>

- Classe Pai: `maior reusabilidade`, `mais genérico`, `maior abstração` <br/>
  ↑ | _sentido da dependência_ | ↑ <br/>
- Classe Filha: `menor reusabilidade`, `mais específico`, `menor abstração` <br/>

![nomeclaturaHeranca](https://github.com/larissajusten/ufsc-object-oriented-programming/blob/main/semana-04/wiki-images/nomaclatura_heranca.png)

![TiposHerancas](https://github.com/larissajusten/ufsc-object-oriented-programming/blob/main/semana-04/wiki-images/tipos_de_heranca.png)
---

## Classe Abstrata
- Abstrato demais (**incompleto**) para ter objetos
- Métodos **podem** ser abstratos
- **Pode** ter atributos e métodos definidos