# Laboratório 3 - Ramificações :arrows_counterclockwise:

Neste roteiro, será simulado um ddesenvolvimento colaborativo **com o uso de um esquema Git Flow** de um projetod de software por uma equipe de ao menos 2 desenvolvedores(as) que chamaremos de "**DevA**" e "**DevB**"

OBS: No caso de euqipes de mais de 2 pessoas, ajustar o roteiro.

---

## Passo à Passo :footprints:

### Parte 1: Preparação :hammer:
1. Verifiquem se o acesso ao [GitHub](https://githb.com) está configurado adequadamente (vide o Laboratory 1 - Git usando chaves SSH);

2. **DevA**: crie um repositório no github com o rao principal `main`para um projeto de desenvolvimento de um sofisticado _Hello, World!_. Escolha uma liscença e crie também um README com informações sobre o projeto";

3. **DevA**: Convide os demais colegas para participar no repositório";

4. **DevB**: ACeite o convite;

5. Clonem o repositório em suas máquinas locais;


### Parte 2: Ramificações sem Conflitos :arrow_upper_right:

6. **DevB**: Crie um ramo `developement` (ou `develop`ou `dev`), implemente uma primeira versão do _Hello, World!_ (a mais simples possível), e compartilhe no github;

7. **DevA**: Atualize o repositório local com as modificações enviadas ao Github pelo(a) colega. Crie um ramo temposrário `issue1` para implementar uma nova funcionalidade: adicionar argumentos de linha de comando para o _Hello World!_e imprimir `Hello, <args[0]>!`;

8. **DevB**: Em paralelo, crie um ramo temporário `issue2` para adicionarcomentários no topo do programa _Hello, World!_ de modo a não criar conflitos com a `issue1`, ou seja, não mex nas mesmas linhas que DevA está mexendo;

9.**DevA**: Faça a mesclagem(_merge_) simples (_fast foward_) de `issue1` com development, exclua o ramo temporário e envie as atualizações ao Github;

10. **DevB** Atualize o repositório local com as modificações enviadas pelo(a) colega ao GitHub, faça a mesclagem sem conflitos (_ort/recursive startegy_) de `issue2` com development, exclua o ramotemporário e evie as atualizações ao GitHub;


### Parte 3: Ramificações com Conflitos :collision:

11. **DevB**: Crie um ramo `issue3` para imlemetar uma nova funcionalidade - adicionar um segundo argumento na linha de comando representadndo a lingua a ser utilizada. O valor "pt-br" neste argumento deverá fazer seu progrma imprimir "Olá, <args[0]>!", sendo que qualquer outra coisa deverá resultar no formato original de "Hello, <args[0]>!";

12. **DevA**: em paralelo, atualize o repositório local com as modificações eniadas pelo(a) colega ao GitHub (no passo 10) e crie um ram `issue4` para reorganizar o código _Hello, World!_ (Exemplo: Melhorar nomes de variáveis, identação, posicionamento de chaves, etc.), de modo a mexer prodpositalmente nas mesmas linhas que 'DevB' está mexendo na `issue3`;

13. **DevB**: Faça a mesclagem simples de `issue3` com `developement`, exclua o ramo temporário e envie as atualizações ao GitHub;

14. **DevA**: Atualize o repositório local com as modificações enviadas pelo(a) colega ao GitHub,faça a mesclagem com conflitos de `issue4` com `development`, resolva maualmente o conflito, exclu o ramo temporário e envie as atualizações ao Github;


### Parte 4: Lançamento de Software :computer:

15. **DevB**: Atualize o repositório local com as modificações enviadas pelo (a) colega ao GitHub, faça a mesclagem de `development`com `main`, adicione a tag `v1.0` e envie tudo ao Github;

16. **DevA**: Atualize o repositório local com as modificações enviadas pelo(a) colega ao GitHub, execute `git log --oneline --decorate --graph --all` e veja como está o grafo de _commits_ no final do exercício;

17. **DevB**: Se o repositório no Github for público, clique em _Insights_ > _Network_ e compare o grafo de __commits_ produzido pelo GitHub com o produzido pelo Git no passo anterior;


### Parte 5: Desafios Extras :crossed_swords:

- Simule um(a) `Dev` começar a implementar uma nova funcionalidade (em um ramo temporário à partir de `development`) enquanto outro(a) cria um ramo `hotfix` direto na `main` para corrigir um bug. Depois do bug corrigido, mescle `hotfix` cm `main`(crie uma nova tag de versão - Exemplo: `v1.01`) e com `development` para que a correção do bug também sej feita na versão de desenvolvimento. Ao concluir a funcionalidade, faça a mesclagem do ramotemporário com `development` e resolva os conflitos se houver. Exclua todos os ramos temporários, verifique o grafo com `git log` para verificar se está tudo certo;

- Crie um ramo temporário para implementar mais uma coisa. Ao concluir, não faça a mesclagem (_merge_), ao invés disso, faça o _rebase_. Veja o grafo com o `git log` para ver adiferença entre um _merge_ e um rebase;

- Facanovamente o exercício do _rebase_, porém logo antes de fazer o _rebase_, envie tudo ao GitHub e peça ao (à) colega para atualizar seu repositório local. Em seguida, faça o _rebase_ e compartilhe novamente no GitHub e peça ao (à) colega para atualizar novamente. Verifique se ocorreu algu, problema, indique-o e diga se caso o(a) colega tivesse feito algu commit em algum ramo, o que aconteceria. 