# Visão Lógica

<a name='visaogeral'>

## 6.1 Visão geral
A visão lógica define a estrutura da arquitetura. O padrão de arquitetura utilizado para o desenvolvimento do sistema é o MVC, conforme diagrama abaixo:
<br><br>![Visão Lógica](https://github.com/williamjmrosa/hora-do-conto/blob/main/MVC.png)
<a name='pacote'>

* View: Resposta a requisições, apresenta as interfaces, formulários e etc. Para fazê-la são utilizados os recursos para implementações visuais, como: HTML, CSS, Template Engine e etc;

* Controller: Faz requisições para a View, para o Model e para a Regra de Negócio, ou seja, realiza a coordenação do fluxo da aplicação.

* Action (Model): Recebe as informações e requisições do pacote Controller e os atribui às respectivas classes do pacote Bean e do pacote
Persistence, utilizando dados de seus modelos;

* Bean: Pacote responsável por receber e armazenar as informações para seus respectivos objetos;

* Persistence: Recebe requisições e realiza as operações relacionadas ao Banco de Dados, utilizando os dados provenientes do pacote Bean. O pacote Persistence também pode enviar dados para o View;

## 6.2 Pacotes de Design Significativos do Ponto de Vista da Arquitetura


