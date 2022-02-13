## Usabilidade em Interfaces Gráficas
- *UI:* lida com a criação de diversos _protótipos_ com baixa e alta fidelidade da interface, bem como elementos de UI que os implementam
- *UX:* lida com a experiência do usuário ao utilizar a aplicação. Preocupa-se com _mecanismos de interatividade_, com _satisfação do usuário_ e com _testes de usabilidade_

![User interface versus user experience](https://www.mangu.com.br/wp-content/uploads/2019/09/ui-ux-1024x445.png)

### Heurísticas de Nielsen
§ 1: `Visibilidade do Status do Sistema`
  > “O sistema deve sempre **manter usuários informados** sobre o que está acontecendo, com feedback apropriado em tempo razoável”

§ 2: `Compatibilidade entre o Sistema e o Mundo Real`:
> “O sistema deve falar a **língua dos usuários**, com palavras e conceitos familiares, e não termos técnicos de desenvolvedores. Siga convenções do mundo real, fazendo com que a informação apareça de forma natural e intuitiva”

§ 3: `Controle e Liberdade para o Usuário`:
> “Usuários frequentemente escolhem funções por engano e precisam de uma saída de emergência claramente marcada para abandonar a situação indesejada sem ter que passar por muito trabalho. Forneça **opções de desfazer e refazer**.”

§ 4: `Consistência e Padronização`:
> “Usuários não devem ter que pensar se a mesma coisa é dita com palavras, símbolos ou cores diferentes. Siga **convenções de plataforma**.”

§ 5: `Prevenção de Erros`:
> “Ainda melhor do que boas mensagens de erro é um design cuidadoso que **previne que o problema ocorra antes de qualquer coisa**. Elimine condições suscetíveis a erro ou cheque esses erros e apresente aos usuários uma opção de confirmação antes que eles concretizem a ação.”
  - Deslizes: Erro inconsciente. (erros de digitação)
  - Enganos:  Erro consciente. (experiência frustrada)

§ 6: `Reconhecimento em vez de Memorização`:
> “Minimize a **carga de memória do usuário** criando objetos, ações e opções visíveis. O usuário não deve ter que lembrar da informação entre uma interação e outra. Instruções para uso do sistema devem ser visíveis ou facilmente recuperáveis quando apropriado.”

§ 7: `Flexibilidade de Facilidade no Uso`:
> “**Aceleradores** – não visíveis ao usuário iniciante – podem frequentemente acelerar/otimizar a interação para usuários experientes, de forma que ambos os tipos de usuários sejam atendidos. Permite que usuários tenham acesso fácil a ações frequentes.”

§ 8: `Estética e Design Minimalista`:
> “Interfaces **não devem conter informação que seja irrelevante** ou raramente necessária. Cada unidade extra de informação compete com as unidades relevantes e diminui sua visibilidade relativa.”
  - Comunicar ao invés de Decorar

§ 9: `Ajude os Usuários com os Erros`:
> “Mensagens de erro devem ser explicadas em linguagem simples, precisamente indicar o problema e sugerir uma solução de forma construtiva.”

§ 10: `Ajuda e Documentação`:
> “Mesmo que seja melhor que o sistema seja utilizado sem documentação, pode ser necessário providenciar ajudar e documentação. Qualquer informação deve ser fácil de ser buscada, voltada à tarefa do usuário, listar os passos para resolver a questão, e não pode ser muito longa.”

## Serialização de objetos
### Persistência
- O conceito de persistência surge justamente como a qualidade de um componente cujo **estado sobrevive ao processo que o criou**.
- Dados persistam mesmo que o sistema não esteja executando
  - Recuperação em casos de erro
  - Compartilhamento do estado interno de objetos

Persistência em python: objetos em Python não são arquivos de texto que podem facilmente ser escritos como uma string. Para isso, utilizamos uma técnica chamada **Serialização**

### Serialização
Duas operações:
1. Load (arquivo >para> programa)
2. Dump (programa >para> arquivo)

- Biblioteca **pickle**: gravar objetos serializáveis diretamente em um arquivo binário
  - Objetos serializados com pickle podem conter código malicioso