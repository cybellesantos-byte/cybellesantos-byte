<!-- Topo: nome e constelação de tecnologias, num céu só (assets/topo.svg) -->
<img width="100%" src="assets/topo.svg" alt="Cybelle Martins, full stack em formação. Constelação do que já sei: Java, Spring Boot, Spring Security, APIs REST, JUnit e Mockito, PostgreSQL, Flyway, HTML e CSS, Bootstrap e JavaScript. Aprendendo agora: React. No horizonte: TypeScript. Aberta a estágio." />


<p align="center">
  <a href="https://cybellesantos-byte.github.io/"><img src="https://img.shields.io/badge/Portf%C3%B3lio-0f766e?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfólio" /></a>
  <a href="https://www.linkedin.com/in/cybelle-martins-417519398"><img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:cybellemartins11@gmail.com"><img src="https://img.shields.io/badge/E--mail-7c3aed?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail" /></a>
</p>

<br>

<img width="100%" src="assets/titulo-na-faculdade.svg" alt="Na faculdade" />

- **Extensionista no Apps4Society:** atuo em duas frentes, como **pesquisadora** nos projetos e como **engenheira de software**
- **Diretora de Pesquisa da SLOTH:** liga acadêmica de ética em Engenharia de Software da UFPB (Out/2026 → Out/2027)

<br>

<img width="100%" src="assets/titulo-sobre-mim.svg" alt="Sobre mim" />

Sou estudante do **5º período de Sistemas de Informação** na **UFPB, Campus IV** (Rio Tinto, PB).

**Antes do código, veio o balcão.** Sou técnica em Comércio e já estagiei
na área. Foi aí que aprendi que um sistema só é bom quando resolve o problema de quem está do
outro lado. Por isso gosto de **entender a regra de negócio antes de escrever a primeira
linha**, e de conseguir explicar cada parte do que construo.

- 🎯 **Foco:** desenvolvimento **full stack**, com base no backend em Java
- 📚 **Estudando agora:** React, estruturas de dados (árvores de busca, heaps e Skip List) e arquitetura backend
- 🧪 **Me importo com:** testes, segurança e operações que não podem dar errado (como dinheiro)
- 🧭 **Também me interessam:** modelagem de dados, ética em Engenharia de Software e uso responsável de IA
- 🌍 **Gosto de** projetos com impacto social e que apoiam a aprendizagem

<br>

<img width="100%" src="assets/titulo-projetos.svg" alt="Projetos" />

<br>

<br>

### 🥟 Galo & Cia

**Gestão de pastelaria e peixaria**, em uso real pela minha família.

Tirou o controle do caderno: caixa, vendas, despesas, repasses e relatórios, mais um
cardápio para o cliente pedir pelo WhatsApp. **291 testes** rodam no GitHub Actions
a cada mudança, e o site só é publicado se todos passarem.

**Como testei:** os testes rodam contra um PostgreSQL de verdade, e não um banco de mentira. Cobrem as regras do
caixa (sangria maior que o dinheiro da gaveta é recusada; sem caixa aberto não há venda), permissões e o cardápio
público. Quebrei cada regra importante de propósito para ver o teste falhar.

<p align="center">
  <a href="https://cybellesantos-byte.github.io/galo-e-cia-demo/"><img src="https://img.shields.io/badge/Testar_a_demo-0f766e?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Testar a demo" height="36" /></a>
  <a href="https://cybellesantos-byte.github.io/galo-e-cia-demo/cardapio.html"><img src="https://img.shields.io/badge/Ver_o_card%C3%A1pio-c2410c?style=for-the-badge&logo=whatsapp&logoColor=white" alt="Ver o cardápio" height="36" /></a>
  <a href="https://github.com/cybellesantos-byte/galo-e-cia"><img src="https://img.shields.io/badge/Ver_o_c%C3%B3digo-24292f?style=for-the-badge&logo=github&logoColor=white" alt="Ver o código" height="36" /></a>
</p>
<p align="center"><sub>A demo é toda fictícia: dá para vender, abrir e fechar o caixa e ver os relatórios, sem acessar dados reais.</sub></p>

`Java 25` `Spring Boot` `PostgreSQL` `Testcontainers` `JavaScript` `Docker` `GitHub Actions`

<br>

<br>

### 📚 EDUPlanner

**Organizador de estudos**, projeto de faculdade que continuei e melhorei. Nasceu em equipe na
disciplina de POO e, depois da entrega, segui evoluindo por conta própria. Hoje está **no ar**.

Disciplinas com notas e faltas, tarefas, planejamento da semana, cronômetro de estudo, anotações e
metas, com avisos de prazo e de faltas perto do limite.

- **Backend:** Javalin com páginas em Thymeleaf, PostgreSQL por JDBC (HikariCP) e migrações com Flyway.
- **Segurança:** login com JWT e BCrypt, recuperação de senha por link de uso único e dados de cada pessoa isolados no banco (RLS).
- **Como é testado:** mais de 1.100 testes (JUnit, Mockito e Testcontainers) com PostgreSQL de verdade, incluindo o isolamento entre usuários (a busca não mostra dados de outra pessoa), a segurança do login e testes que conferem o próprio CI. Rodam no GitHub Actions a cada mudança.
- **Entrega:** Docker e Render.

<p align="center">
  <a href="https://eduplanner-br.onrender.com"><img src="https://img.shields.io/badge/Abrir_o_sistema-0f766e?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Abrir o sistema" height="36" /></a>
  <a href="https://github.com/cybellesantos-byte/eduplanner-br"><img src="https://img.shields.io/badge/Ver_o_c%C3%B3digo-24292f?style=for-the-badge&logo=github&logoColor=white" alt="Ver o código" height="36" /></a>
</p>

`Java 25` `Javalin` `Thymeleaf` `PostgreSQL` `Flyway` `JWT` `Testcontainers` `Docker` `GitHub Actions`

<br>

<br>

### 🩺 Vitallis

**Gestão para profissionais autônomos da saúde**, projeto pessoal: contas, pacientes,
agendamentos e controle financeiro, com cobranças, pagamentos, pacotes de sessões e créditos.

- **Multi-tenant:** cada profissional só enxerga os próprios dados, com controle de acesso por conta e papel.
- **Dinheiro sem erro:** transações garantem que um pagamento nunca fique registrado pela metade.
- **Segurança:** login com Spring Security e JWT assinado com chaves RSA.
- **Como testei:** mais de 340 testes, com PostgreSQL de verdade, e testes de concorrência para o dinheiro: dois pagamentos ao mesmo tempo não podem deixar o registro pela metade. Provei cada trava quebrando-a de propósito e vendo o teste falhar.

`Java 25` `Spring Boot` `Spring Security` `JWT (RSA)` `PostgreSQL` `Flyway` `Testcontainers`

<sub>🔒 O Vitallis é privado. Posso mostrar o código e explicar as decisões numa conversa.</sub>

<br>

<br>

### ♻️ Mandabaa

**Plataforma que conecta cidadãos a cooperativas de reciclagem de PET**, projeto de
Engenharia de Software em equipe (UFPB). O cidadão acumula pontos pelas entregas e troca por
cupons de desconto ou cashback; as empresas parceiras gerenciam ofertas e acompanham o impacto.

- **Minha parte:** busca de pontos de coleta feita com TDD (testes escritos primeiro, 36 falhando; depois a implementação mínima e a refatoração), erros de acesso reproduzidos em teste antes de corrigir (um usuário vendo dados de outro), roteiros e checklists de aceite.
- **Qualidade:** mais de 150 testes automatizados, com roteiros e checklists de aceitação.
- **Segurança:** login com Spring Security e JWT, com perfis de cidadão e de empresa.

<sub>🤝 Projeto em equipe: o código está no repositório de uma colega.</sub>

`Java 21` `Spring Boot` `Spring Security` `JWT` `PostgreSQL` `JUnit` `Mockito` `Docker`

<br>

<img width="100%" src="assets/titulo-ferramentas.svg" alt="Ferramentas do dia a dia" />

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,postgres,docker,maven,git,github,githubactions,idea,vscode,html,css,bootstrap,js&perline=8" alt="Java, Spring, PostgreSQL, Docker, Maven, Git, GitHub, GitHub Actions, IntelliJ, VS Code, HTML, CSS, Bootstrap, JavaScript" />
</p>

<br>

<img width="100%" src="assets/titulo-fora-do-codigo.svg" alt="Fora do código" />

- 📖 Sempre com um livro por perto.
- 🎸 Nas horas livres, violão.

<br>

<p align="center">
  <i>"Um sistema bom é aquele que alguém consegue usar no dia mais corrido da semana."</i>
</p>

<img width="100%" src="assets/rodape.svg" alt="" />
