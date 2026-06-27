## O que é Arquitetura de Software?

Quando a gente começou a pensar em como o sistema ia ser construído de verdade (e não só o protótipo no Figma), surgiu a pergunta: "afinal, o que é arquitetura de software?". A gente percebeu que não é só um desenho bonito pra colocar no relatório. É, na prática, o conjunto de decisões que a equipe toma antes de sair escrevendo código, decidindo onde cada parte do sistema vai morar, como uma parte vai falar com a outra e o que fazer quando o projeto crescer.

Pra ficar mais fácil de entender, pensamos assim: é como a planta de uma casa. Antes de levantar parede, alguém precisa decidir onde fica o quarto, onde fica a cozinha, por onde passa a fiação elétrica e o encanamento. Se isso não for pensado antes, dá pra construir a casa de qualquer jeito, mas depois fica muito mais difícil (e caro) consertar ou aumentar. Com o software é a mesma coisa: a arquitetura é o que define como o nosso sistema vai ser organizado por dentro, antes da gente sair escrevendo qualquer linha de código de verdade.

No nosso caso, decidimos separar o sistema em partes bem definidas: o **frontend** (React), que é a parte que o usuário vê e usa, o **backend** (Flask), que cuida das regras do sistema, e o **banco de dados** (PostgreSQL), que guarda as informações. Cada parte tem uma função clara, e isso não é por acaso — é uma decisão arquitetural.

### Por que isso é importante?

Se a gente simplesmente começasse a programar sem pensar em arquitetura, o projeto provavelmente ia funcionar no começo, mas com o tempo ia virar uma bagunça difícil de entender e de continuar. Pensar na arquitetura antes ajuda a equipe a:

- Saber onde cada coisa deve ficar no código;
- Evitar que um problema em uma parte do sistema quebre todo o resto;
- Conseguir trabalhar em equipe sem um atrapalhar o outro;
- Ter mais facilidade pra adicionar novas funcionalidades no futuro.

### Como a arquitetura impacta o sistema

**Escalabilidade**
Se um dia a plataforma for usada por várias escolas ao mesmo tempo, ter o frontend e o backend separados ajuda a aumentar a capacidade do sistema sem precisar refazer tudo. Por exemplo, conseguimos rodar várias "cópias" do backend funcionando ao mesmo tempo, sem precisar tocar no frontend.

**Segurança**
Com a autenticação centralizada em um módulo só, garantimos que cada perfil (Administrador, Professor, Responsável) só acesse o que realmente pode acessar. Um responsável, por exemplo, não consegue entrar na área do professor. Isso é uma decisão de arquitetura que protege os dados de todo mundo.

**Desempenho**
Pensar na arquitetura também ajuda o sistema a ser mais rápido. Como o frontend só pede exatamente o dado que precisa pro backend (em formato JSON, bem leve), a página não fica pesada nem lenta carregando coisa desnecessária.

**Manutenção**
Como cada parte do sistema tem sua responsabilidade bem separada, se um bug aparecer na área do professor, por exemplo, a gente consegue corrigir só ali, sem o risco de quebrar a área do responsável ou a do administrador. Isso facilita muito a vida da equipe na hora de revisar e corrigir o código.

**Evolução do sistema**
O projeto começou só como um protótipo no Figma, mas já sabemos que ele vai crescer: vão surgir novas telas, novos relatórios, talvez até um aplicativo no futuro. Uma boa arquitetura é o que permite que esse crescimento aconteça sem precisar "demolir e reconstruir a casa toda" a cada nova ideia que a equipe tiver.

### Resumindo

No fim das contas, percebemos que a arquitetura de software impacta diretamente a qualidade geral do projeto. Um sistema bem arquitetado tende a travar menos, ser mais fácil de entender por qualquer integrante da equipe, aceitar mudanças sem grande dor de cabeça e durar mais tempo sem precisar ser todo reescrito. Ou seja, pensar bem na arquitetura desde o início não é um "passo extra burocrático" do trabalho acadêmico — é o que faz a diferença entre um sistema que cresce de forma saudável e um sistema que vira um problema conforme o tempo passa.
