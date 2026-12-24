# Automação com Maven :gear:

Neste roteiro, vamos construir uma aplicação simples, que lê dados disponíveis na internet, em formato _.csv_, utilizando a biblioteca [APACHE Commons CSV](https://commons.apache.org/proper/commons-csv/). Em seguida, transformaremos essa primeir aplicação em uma A.P.I. e criaremos um outro projeto que depende dela. A automação do _build_ e a gestão das dependências será feita pelo [APACHE MAVEN](https://maven.apache.org/).

Este roteiro pode ser feito sozinho ou em grupo (no estilo programação em pares). Caso seja feito em grupo, aproveito para compartilhar o código no GitHub e divida as tarefas entre os membros do grupo, enviando  obtendo o código do repositório compartilhado.

O resultado final do roteiro deste laboratório estará disponível num [repositrio do GitHub](https://github.com/vitorsouza/pi1-lifexprinter). Recomenda-se, no entanto, seguir o roteiro primeiro, sem olhar o código pronto, deixando para compará-lo com seu resultado posteriormente ou consultando pontualmente em caso de dúvida.

---

## Criação do Projeto :seedling:

1. Pense num `groupId` para seu projeto (lembrando que comumente usa-se o endereço da sua organização na _Web_ invertido - Por exemplo: os projetos do [LABES/UFES](https://labes.inf.ufes.br/) utilizam `br.ufes.inf.labes`);

2. Pense num `artifactId`para seu projeto com base no nome que deseja dar a ele. O propósito do projeto será ler dados de expectativa de vida em diferentes países ao longo do tempo à partir de um arquivo _.csv_ e imprimii-los de maneira ordenada;

3. Crie o projeto utilizando o arquétipo  `maven-archetype-quickstart`. Lembre-se de ajustar a versão do JAVA no arquivo `pom.xml`;

4. Aproveite para fazer o controle de versões do seu projeto com o Git. O [repositório `github/gitignore` no Github](https://github.com/github/gitignore/) possui exemplos de `.gitignore` interessantes para projetos JAVA e projetos gerenciados com o Maven (você pode copiar o conteúdo de ambos para o seu `.gitignore` do seu projeto);

5. Teste o empacotamento e a execução do seu projeto. Se quiser, configure o _plugin_ JAR para indicar a casse principal do projeto.


---


## Implementado a leitura dos dados do arquivo _.csv_ :bookmark_tabs: