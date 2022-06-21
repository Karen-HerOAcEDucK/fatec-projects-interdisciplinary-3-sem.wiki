# Banco de Dados

 Iniciamos a criação de banco de dados com a plataforma Workbench na forma relacional em MySql com a linguagem SQL. Essa arquitetura foi trazida por possuir uma maior facilidade em relacionamentos densos, os quais possuem uma alta demanda em nossa aplicação. Tratando-se de performance de escopo inicial, talvez tenhamos problemas nas opções de Históricos, pois os mesmos baseiam-se nas ações do usuário dentro da plataforma. Já a longo prazo, seria prudente considerar a utilização de banco de dados não relacional, NoSql, para a aplicação, evitando que a mesma se torne lenta devido ao acúmulo de dados.

 Levando em consideração apenas um período inicial de 6 meses, o conceito de replicabilidade de dados não gerará grande impacto em nosso projeto. Caso consideremos a utilização de replicabilidade de dados, o MySql traz alguns tipos desse recurso que torna o processo mais simples, um dos tipos a ser considerado seria o Master-Slave, que seria termos um servidor atuando como master e outros servidores atuando com Slave. O master por sua vez iria gravar em um log binário, todos os comandos de alterações da base de dados, fazendo com que todas as alterações ocorridas nele fossem imediatamente replicadas para os servidores Slave. A maior dificuldade para a implementação de tal ferramenta é a infraestrutura necessária para manter tudo funcionando perfeitamente, mesmo considerando conceitos de nuvem, ainda traria altos custos para o projeto, os quais não foram inicialmente implementados.

# Modelagem

O banco de dados consiste em 4 grandes tabelas, sendo a central de toda a estrutura, a tabela de usuários. Sua construção é simples, porém seus relacionamentos entre as tabelas são indispensáveis, fazendo com que todos os dados estejam interligados de forma inteligente, permitindo que a aplicação fique rápida sem a necessidade de trazer grandes estruturas de dados para uma aplicação que visa a simplicidade.

As tabelas que compõem o banco de dados são:

- Users;

- Historic;

- Diagnostic;

- Symptom.

![Modelagem do Banco de Dados](https://github.com/Karen-HerOAcEDucK/fatec-projects-interdisciplinary-3-sem/blob/main/Documenta%C3%A7%C3%A3o/Design/Banco%20de%20Dados.jpg)