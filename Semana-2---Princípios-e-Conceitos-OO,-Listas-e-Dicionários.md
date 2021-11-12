### Encapsulamento
- O encapsulamento permite **esconder** o `estado` do objeto e a `implementação de suas operações` (escondendo a informação).
- A **complexidade é reduzida** ao escopo das chamadas de operação.
- _Reduz a propagação de erros_.
- Centraliza o tratamento das regras de negócio > **reduz duplicação** > evita inconsistência (**DRY**).
- Dados só devem ser modificados pelas operações que são parte do objeto -> **acesso é através da interface do objeto**.
- `A interface de um objeto é o conjunto das suas operações públicas`.

#### Visibilidade
- Pública `+`: (padrão em Python) atributos e operações são **visíveis dentro da própria classe** e para todas as outras classes que a importarem.
- Protegida `#`: somente acessível pelas subclasses (não contemplada em Python). Convenção de **_** no início do nome.
- Privada `–`: atributos e operações ficam ocultos e só devem ser acessados na implementação da própria classe. Em Python usa-se: __ no início do nome para simular (Python troca <__nome> por _NomeClasse__nome).

#### Componentes de um objeto
`Estado` // `Comportamento` // `Identidade`

**Estado**:
- O estado é representado pelos **valores das propriedades** (seus atributos) de um objeto em um determinado momento.

**`Atributos X variáveis locais`** <br/>
~ Um atributo é uma característica relevante presente em um objeto durante toda a vida deste objeto. <br/>
~ Variáveis temporárias não devem ser declaradas como atributos. <br/>

**Comportamento**:
- Determina: como um **objeto age e reage**.
- Determinado: pelo **conjunto de operações** que o objeto pode realizar.
- A `interface` de um objeto é formada pelas operações públicas de um objeto.

**Identidade**:
- Identificador do objeto (object handle).
- Endereço de memória de um objeto.

### Listas, Dicionários e Similares

#### Listas
- Coleções heterogêneas de objetos.
- Diferentes tipos de dados.
- Podem ser ‘fatiadas’ (slice) como as strings.
- **Diferente das strings, são mutáveis**.

#### Tuplas
- Listas `imutáveis`
- Não se pode acrescentar, apagar ou atribuir.
- Representada por parênteses (opcionais).
- Podem ser **convertidas em listas** e vice-versa.
- Pode conter elementos mutáveis, mas não podem ser ‘re-atribuídos’.

#### Sets and Frozensets
- sequencia unívoca (sem repetições) não ordenada.
- implementam operações de conjuntos: união, intersecção e diferença.

**set**: mutável.<br/>
**Frozenset**: imutável.<br/>

`O que acontece quando uma lista é convertida para set ou frozenset?` Repetições são descartadas!

#### Dicionários
- Listas de associações.
- _chave única_ ⇒ _valor_ (qualquer tipo de dado).
- **chave** precisa ser **imutável**: normalmente string.
- Python não garante ordenação das chaves, ou preservação da ordem.

[] - Adicionar (tipos)[https://nbviewer.org/github/ricardoduarte/python-para-desenvolvedores/blob/master/Capitulo5/Capitulo5_Tipos.ipynb]