### Projetos:

* Modulo1
* Modulo2
* SQLite

### Java Archive 

* [JAVAMAIL](https://github.com/luhoscher/TrabalhoARQeGER/wiki/Sobre-JAVAMAIL): activation.jar, javax.mail.jar
* [ROME](https://github.com/luhoscher/TrabalhoARQeGER/wiki/Sobre-o-ROME): rome-1.7.0.jar, rome-utils-1.7.0.jar, slf4j-api-1.7.16.jar

Para saber mais sobre o [RSS](https://github.com/luhoscher/TrabalhoARQeGER/wiki/Sobre-RSS).

### DESCRIÇÃO DO TRABALHO

**1) Introdução ao trabalho:**

João Silva é um economista que opera na bolsa de valores. A maioria das ações de sua carteira é de alto risco
e muito sensível as especulações do Dólar Americado.
Com o objetivo de evitar prejuízos, João sempre está atento as notícias do mercado. Ele consulta os
principais sites várias vezes por dia.
Dentre os sites preferidos de João estão:
* valor.com.br
* infomoney.com.br
* economia.uol.com.br

Porém nem sempre João consegue captar as principais notícias, pois algumas vezes elas surgem durante o
almoço ou em algum horário que ele não está trabalhando.
Visando evitar problemas, João precisa de um sistema que lhe avise quando surgirem notícias relacionadas
ao Dólar. Mesmo sem muitos conhecimentos sobre o desenvolvimento de software, João elaborou alguns que
requisitos que o sistema precisa contemplar:
* Permitir o cadastro de sites para buscas
* Permitir o cadastro de termos/assuntos de buscas
* Permitir o cadastro de horários de verificação
* Permitir consultar o título e o link das notícias encontradas
* Permitir verificações manuais (sem agendamento)
As notícias encontradas precisam ser enviadas por e-mail (somente enviar título e link)

**2) Detalhes técnicos do trabalho**

* Deve ser utilizado o banco de dados SQLite, com o objetivo de facilitar a instalação dos softwares
* A busca das notícias deve utilizar a tecnologia RSS
O trabalho deve ser compatível os sites preferidos de João. Segue a URL RSS destes sites:
◦ http://www.valor.com.br/rss
◦ http://rss.uol.com.br/feed/economia.xml
◦ http://www.infomoney.com.br/ultimas-noticias/rss

* Deve ser desenvolvido dois softwares (módulos):
◦ Software 1:
▪ Área para cadastros e verificações manuais
▪ Precisa de interface gráfica com o usuário
▪ Será aceito interação com o usuário por meio do console
◦ Software 2:
▪ Software que ficará verificando notícias nos horários agendados
▪ Não terá interface gráfica
▪ Precisa rodar em segundo plano
▪ Gravar arquivo de log para encontrar possíveis erros ou mensagens

* Detalhes comuns para os ambos os softwares
◦ Utilizar arquitetura MVC
◦ O aluno tem liberdade para escolher a maneira como será feito o acesso e a persistência de
dados, desde que respeite a arquitetura MVC
◦ Os softwares devem desenvolvidos com a linguagem java

**3) Considerações da matéria de Gerência de Configuração**
* Utilize o GitHub para controle de versão
* Utilize o GitHub para controle de mudanças
* Todos os commits devem ser estar acompanhados de comentários com o #ID da atividade/solicitação
* de mudança
* O projeto no GitHub deve ser público
* As instruções de instalação do software devem estar especificados em uma Wiki

**4) Considerações da matéria de Arquitetura de Software**

Utilize o maior número biblioteca/componentes já existentes, preferencialmente open source
Para regras e algoritmos comuns aos dois softwares, construa componentes que podem ser utilizados
em ambos os softwares
É obrigatório entregar o diagrama de componentes dos softwares desenvolvidos
Este diagrama também deve ficar disponível no GitHub

**5) Critérios de avaliação**

* Arquitetura de software
◦ Projeto de arquitetura (diagrama de componentes)
◦ Softwares estão de acordo com o projeto de arquitetura
◦ Seguir todas as considerações do item 4

* Gerência de configuração
◦ Controle de versão e mudanças realizados exclusivamente por meio do Github
◦ Completude e clareza nas informações cadastradas no Github (atividades, commits, wikis...)
◦ Seguir todas as considerações do item 3

Critérios para ambas as matérias
◦ Entrega do trabalho:
▪ Será realizado pelo Moodle
▪ Disponibilizar do link do GitHub
▪ Data: 28/11/2017
◦ Apresentação
▪ Data: 28/11/2017
▪ Tempo mínimo de apresentação: 30 minutos
▪ Tempo máximo de apresentação: 45 minutos
◦ Cumprimento de todos os detalhes técnicos expostos no item 2
◦ Cumprimento dos requisitos básicos expostos no item 1

**6) Observações e dicas**

* Para leitura do RSS existem várias bibliotecas disponíveis na internet
* Para que o software 2 rode em segundo plano e busque as informações nos horários agendados, são sugeridas duas opções:
◦ Utilizar a classe Thread, ou
◦ Utilizar alguma biblioteca de terceiro