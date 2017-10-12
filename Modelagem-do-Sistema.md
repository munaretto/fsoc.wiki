<h1>Modelagem do Sistema</h1>
Apesar de se tratar de um sistema, de início, simples, sendo o seu núcleo constituído básicamente por um algorítmo de busca em largura (BFS) em um grafo não dirigido, resolvemos seguir um processo simplificado de especificação e modelagem de software, para melhor documentar todo o processo de desenvolvimento e garantir qualidade nos artefatos produzidos.
<h2>Requisitos do Sistema</h2>
<h3>Requisitos Funcionais</h3>

<strong>RF#0001</strong>: Selecionar caso de teste a ser executado

<strong>Descrição</strong>: Deverá ser possível, por parte do usuário, selecionar qual o caso de teste a ser executado no momento. Os casos de teste já deverão estar cadastrados previamente.

<strong>Requisitos Não-Funcionais Associados:</strong>  Não há

***

**RF#0002:** Exibir informações sobre o sistema

**Descrição:** Deverá ser possível ao usuário visualizar as informações referentes ao projeto fsoc, como o seu propósito, autores, professor responsável, meios de contato e endereço do repositório.

**Requisitos Não-Funcionais Associados:**  Não há

***

**RF#0003:** Sair do sistema

**Descriçao:** Deverá ser possível que o usuário feche o programa a qualquer momento.

**Requisitos Não-Funcionais Associados:**  Não há

***

**RF#0004:** Exibir resultado do caso de teste selecionado

**Descrição**: Deverá ser possível que o usuário visualize o resultado do processamento para o caso de teste previamente escolhido.

**Requisitos Não-Funcionais Associados:** 
<ul>
<li>RNF#0001</li>
<li>RNF#0002</li>
<li>RNF#0003</li>
<li>RNF#0004</li>
<li>RNF#0005</li>
<li>RNF#0006</li>
</ul>

<h3>Requisitos Não-Funcionais</h3>

***

<strong>RNF#0001</strong>: Ao exibir o processamento de um caso de teste, deve ser exibido na tela para o usuário o nome do caso de teste.

***

<strong>RNF#0002</strong>:Ao exibir o processamento de um caso de teste, deve ser exibido na tela para o usuário o nome do correntista inicial

***

<strong>RNF#0003</strong>: Ao exibir o processamento de um caso de teste, deve ser exibido na tela para o usuário o nome do correntista final

***

<strong>RNF#0004</strong>:Ao exibir o processamento de um caso de teste, deve ser exibido na tela para o usuário a lista de transferências a serem feitas

***

<strong>RNF#0005</strong>:Ao exibir o processamento de um caso de teste, deve ser exibido na tela para o usuário o tempo utilizado para a execução do algorítmo.

***

<strong>RNF#0006</strong>:Caso não haja ligação entre os dois correntistas, uma mensagem com os dizeres "Não há ligação entre o correntista inicial e o correntista final" deve ser exibida na tela para o usuário
<h2>Diagrama de Contexto de Trabalho</h2>
<h2>User Story e User Story Mapping</h2>
<h2>Diagrama de Classes</h2>
![diagrama classe imgbb.com](https://ibb.co/gPQbvb)