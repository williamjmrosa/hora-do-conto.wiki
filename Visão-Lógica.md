# Visão Lógica

<a name='visaogeral'>

## 5.1 Visão geral
Descreve as classes e dinâmicas utilizadas no padrão de arquitetura que será utilizado no desenvolvimento do sistema.
<br><br>![Visão Lógica](https://github.com/williamjmrosa/hora-do-conto/blob/main/VisãoLógica.PNG)
<a name='pacote'>

* View: Componente que contém as visões do projeto, ou seja, as interfaces,
formulários e entre outras coisas;

* Controller: Componente que recebe as informações e requisições do pacote view
e os despacha para devida classe de controle, o controller se comunica com classes
BusinessLogic que contém as regras de negócio do sistema;

* Action: pacote que receberá as informações e requisições do pacote
controller e os atribui às respectivas classes;

* Bean: pacote que recebe e armazena as informações referentes a seus respectivos
objetos;

* Persistence: pacote que recebe as requisições e realiza as operações relacionadas
ao Banco de Dados;

## 5.2 Pacotes de Design Significativos do Ponto de Vista da Arquitetura


