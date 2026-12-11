Estudos de Git e GitHub

Este arquivo reúne minhas anotações sobre Git e GitHub, com conceitos e comandos que estou aprendendo durante os estudos.

Git

O Git é um sistema de controle de versão. Com ele consigo acompanhar as alterações feitas nos arquivos de um projeto, consultar seu histórico e trabalhar em diferentes versões do código.

GitHub

O GitHub é uma plataforma online que permite armazenar repositórios Git e colaborar com outras pessoas. Também oferece recursos como Pull Requests e Code Review.

Working Directory

O Working Directory é o diretório de trabalho do projeto. É nele que ficam os arquivos que estou criando ou modificando antes de preparar essas alterações para um commit.

Staging Area

A Staging Area é a área de preparação do Git. Nela seleciono quais alterações quero incluir no próximo commit. Assim, posso escolher exatamente o que será registrado no histórico do projeto.

Git Add

Para adicionar um arquivo à Staging Area, utilizo `git add nome-do-arquivo`. Quando quero preparar todas as alterações do diretório atual, posso utilizar `git add .`.

Git Status

O comando `git status` mostra a situação atual do repositório. Com ele consigo verificar quais arquivos foram modificados, quais estão preparados para commit e quais ainda não estão sendo acompanhados pelo Git.

Git Log

Para consultar o histórico de commits, utilizo `git log`. Esse comando apresenta informações sobre os registros realizados, como autor, data e mensagem de cada commit.

Commit

O commit registra no histórico as alterações que foram preparadas na Staging Area. Para criar um registro, utilizo `git commit -m "mensagem"`. A mensagem descreve o que foi alterado e ajuda a acompanhar o histórico do projeto.

Push

O Push envia os commits do repositório local para um repositório remoto. Um exemplo é `git push origin develop`, que envia os commits da branch develop para o remoto chamado origin.

Pull

O Pull busca as atualizações do repositório remoto e integra essas alterações à branch local em que estou trabalhando. Um exemplo é `git pull origin develop`.

Esse processo combina a busca das alterações com a integração delas ao código local.

Clone

O Clone cria uma cópia local de um repositório remoto, incluindo seus arquivos e histórico de commits. Para clonar um projeto, utilizo `git clone URL`, substituindo URL pelo endereço do repositório.

Branch

A Branch é uma ramificação do projeto que permite desenvolver funcionalidades ou realizar correções sem alterar diretamente a branch principal. Isso facilita a organização do trabalho e permite desenvolver diferentes partes do projeto separadamente.

Git Switch

O comando `git switch` é utilizado para trocar de branch. Por exemplo, `git switch develop` permite mudar para a branch develop.

Também posso criar uma nova branch e mudar para ela utilizando `git switch -c nome-da-branch`.

Tag

A Tag marca um ponto específico do histórico do projeto. Geralmente é utilizada para identificar versões importantes, como uma versão 1.0. Para criar uma tag, utilizo `git tag v1.0`.

Merge

O Merge permite unir as alterações de uma branch em outra. Por exemplo, depois de terminar uma funcionalidade em uma branch de desenvolvimento, posso integrar suas alterações à branch principal.

Pull Request

O Pull Request é uma solicitação para integrar as alterações de uma branch em outra. Em plataformas como o GitHub, ele permite apresentar as mudanças para análise antes de serem incorporadas ao projeto.

Code Review

O Code Review é a revisão do código realizada antes da integração das alterações. Outros desenvolvedores podem analisar o que foi feito, identificar possíveis problemas e sugerir melhorias. Esse processo ajuda a manter a qualidade e a organização do projeto.

Remote

Remote representa a configuração de um repositório remoto associado ao projeto local. Essa configuração permite enviar e buscar alterações entre os repositórios. Para consultar os remotos configurados, utilizo `git remote -v`.

Origin

Origin é o nome padrão que o Git costuma utilizar para identificar o primeiro repositório remoto configurado. Esse nome é uma referência que pode ser utilizada nos comandos, como em `git push origin develop`.

Upstream

Upstream pode ser utilizado para identificar o repositório original de um projeto quando trabalho com um fork. Assim, consigo manter uma conexão com o projeto de origem e buscar atualizações dele.

O termo também aparece nas branches de acompanhamento, indicando qual branch remota uma branch local acompanha.

Backup

O Backup é uma cópia de segurança do projeto. Posso manter uma cópia em outro local ou repositório remoto para reduzir o risco de perder meu trabalho. O Git ajuda nesse processo porque mantém o histórico das alterações, mas é importante ter cópias independentes também.
