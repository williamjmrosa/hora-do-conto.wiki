# Introdução
Este documento especifica os requisitos do sistema web “Hora do Conto”, que disponibiliza ao grupo de desenvolvimento as informações necessárias da estrutura geral para implementação e testes do sistema.

<a name='Finalidade'>

 ## 1.1. Finalidade
Este documento fornece uma visão geral da arquitetura do sistema, demonstrando como será o comportamento de diferentes partes do sistema.
O objetivo deste documento é disponibilizar a base estrutural para desenvolvimento do sistema.


<a name='Escopo'>

 ## 1.2. Escopo
Este documento será utilizado como piloto para o desenvolvimento do produto. Dessa forma, as predefinições do funcionamento geral já estarão fixadas, o que facilitará a lógica para o grupo de desenvolvimento.

<a name='Definições'>

## 1.3 Definições, Acrônimos e Abreviações
Para interpretação deste documento, serão necessários conhecimentos de alguns acrônimos e abreviações que estão descritos a seguir:
### 1.3.1 Identificação dos Requisitos<br>
Para identificação dos requisitos do sistema neste documento, é necessário observar os identificadores únicos que os requisitos possuem. Por exemplo, os Requisitos Funcionais são precedidos pela notação [RF000] e os Requisitos Não Funcionais pela notação [RNF000].
Os Casos de Uso elaborados com base nos requisitos funcionais e não funcionais do sistema, são identificados na seção de Visão de Casos de uso do deste documento.
### 1.3.2 Propriedade dos Requisitos<br>
Para padronizar a prioridade de cada requisito que será desenvolvido no sistema, são descritas as notações: "Essencial", "Importante" e "Desejável".<br>
**Essencial** é o tipo de requisito que é imprescindível para o funcionamento do sistema. Ou seja, se não for desenvolvido, o sistema não funcionará.<br>
**Importante** é o tipo de requisito que não impedem a publicação do sistema, no entanto, caso não seja implementado não irá satisfazer completamente o propósito do sistema.<br>
**Desejável** é o tipo de requisito que não afetará o funcionamento geral do sistema, porém, é sempre importante reservar uma parte do tempo de desenvolvimento para que esses requisitos sejam analisados, pois podem melhorar a experiência do usuário do sistema.<br>
<a name='Referências'>

## 1.4 Referências
Preencher após a elaboração do documento.

<a name='Visão'>

## 1.5 Visão Geral
Além desta seção introdutória, o documento apresenta as seguintes seções:<br>
**Seção 2: Representação Arquitetural** - Na seção de Representação Arquitetural estarão listados os tipos diferentes de visões da organização da arquitetura do software.<br>
**Seção 3: Metas e Restrições da Arquitetura** - Na seção de Metas e Restrições de Arquitetura, estarão descritas as restrições de requisitos que atingem diretamente a arquitetura do sistema.<br>
**Seção 4: Visão de Casos de Uso** - Nesta seção encontram-se a representação gráfica dos casos de uso do sistema.<br>
**Seção 5: Visão Lógica** - Nesta seção estarão descritas a estrutura da arquitetura do sistema.<br>
**Seção 6: Visão de Processos** - Nesta seção estará a descrição sobre os atributos de qualidade do sistema, de tempo de execução, como por exemplo desempenho e confiabilidade.<br>
**Seção 7: Visão da Implementação** - Nesta seção, estarão listados os recursos tecnológicos como frameworks, tipo de linguagem de programação, banco de dados e recursos de design que serão utilizados no desenvolvimento do sistema.<br>
**Seção 8: Tamanho e Desempenho** - Nesta seção, estarão descritas as capacidades do sistema para processamento de informações simultâneas e como essa característica acontece.<br>
**Seção 9: Qualidade** - Nesta seção, estarão descritos os padrões abordados com relação ao código-fonte, bem como os principais fatores da Qualidade de Software, como: extensibilidade, compatibilidade, portabilidade, integridade e facilidade de uso.<br>
