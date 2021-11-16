## Diagrama de Classe
### UML (Unified Modeling Language)
- Criada em 97 pelo OMG (Object Management Group) que unificou as diferentes notações da época
- **Notação gráfica**
- Independente de linguagem
- **Possibilita** construir modelos destacando aspectos importantes
- **Esconde** detalhes irrelevantes na modelagem
- Mais usado

‣ Como pode ajudar
- **Desenvolver software**: tarefa complexa
  - `Especificação de requisitos` // `Implementação` // `Manutenção` // `Adaptação/Evolução` // `Time com múltiplos dev's`
- **Criação da 'planta' do sistema**: planejamento <br/>

‣ Porque usar
- **`Boas abstrações`** = programação simples = `legibilidade` & `manutenibilidade` & `extensibilidade` <br/>
- **`Más abstrações`** = spaguetti code = `rigidez` & `fragilidade` & `complexidade` & `redundância`

‣ Modelos
- Esboço [**pensar**]: comunicar e promover discussão sobre certos aspectos
- Planta/diagrama(blueprint) [**completude**]: construir sw sem tomar decisões de projeto
- Programas executáveis: código sendo gerado a partir de especificação de modelos 

## Diagrama de Classe (geral)
- **Objetivo:** modelar a estrutura estática.
- Descreve elementos (classes) e suas características
- Descreve relacionamentos entre as classes
- Pode ser usado para gerar código automaticamente

![DiagramaDeClasse](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d6/Uml_diagram2.png/420px-Uml_diagram2.png)

### Classes e Objetos
**Diagrama de Objetos**: _valor_ de objetos em um _dado instante_ "snapshot"
**Diagrama de Classe**: diagrama genérico correspondente a estrutura da classe

![DiagramaDeClasseVSDeObjeto](https://infocenter-archive.sybase.com/help/topic/com.sybase.stf.powerdesigner.docs_12.1.0/html/clug/objdiag.gif)

#### Relacionamento entre classes
Principais tipos de relacionamento
- **Associação**
  - **Agregação** e **Composição**
- **Dependência**
- **Generalização**

#### Associação
- Representam relações entre objetos
- Navegabilidade: ⬅ `unidirecional` / ⬌ `bidirecional` / ━ `bidirecional ou não determinada`
- Multiplicidade: **﹡** : **0..﹡** : **1..﹡** `muitos/vários/zero` / **0..1** `zero ou um` / **1** `exatamente um` / **2..4** : **6..8** `faixa especificada`
- N-ária: ligações não direcionais entre todas as partes
- **Classes associativas**: permite adicionar atributos e operações a relacionamento entre classes (útil para relações bidirecionais = `consistência`)

#### Agregação 
- Tipo de associação
- Objetos da classe B são partes da classe A
- Partes (classe B) **podem existir** sem o todo (classe A) (compartilhados)
- **losango não preenchido na conexão**

#### Composição
- Tipo de associação
- Objetos da classe B são partes da classe A
- Partes (classe B) **NÃO podem existir** sem o todo (classe A)
- **losango preenchido na conexão**

![ComposicaoAgregacaoAssociacao](https://slideplayer.com.br/slide/13189046/79/images/3/Composi%C3%A7%C3%A3o%2C+Agrega%C3%A7%C3%A3o+e+Associa%C3%A7%C3%A3o.jpg)

#### Generalização (herança)
- Classe B é uma especialização da classe A
- Classe A é uma generalização da Classe B

#### Dependência
- Um objeto **depende** de outro (utilização)
- linha pontilhada com seta

#### Grau de acoplamentos: Dependencia > Associação > Agregação > Composição > Generalização

![ligacaoUML](https://lh3.googleusercontent.com/proxy/ylCvczTkhdDlietVBQ-dyQerhG_TJOtwYUX3S4yTsOq4IDy42zBDrJZUYSW-KyctLJNL7mpwmdGPLRnhqQ)


















