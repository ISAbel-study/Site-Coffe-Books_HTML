# Site-Coffe-Books_HTML
Site Coffe&amp;Books feito apenas com HTML

**Link de acesso a página web do site Coffee&amp;Books: https://isabel-study.github.io/Site-Coffe-Books_HTML/**

---

### **Justificativa: Estruturação das Tabelas**

Para a estruturação visual, o layout ficar organizado usei algumas tags usadas com as tag `<table>` e suas células `<td>`

<!-- Colocar comentário no readme final: As tags colspan, diz para a célula da "capa" ocupar o espaço de duas colunas e valign,garate que o texto comecem no inicio da celula e não fiquem 'flutuando' no meio dela e 	align, serve para para centralizar os títulos e imagens[...] 
 	As tags cellspacing="10", espaçamento entre as células da tabela e cellpading="0", espaçamento interno das células,aqui é 3, ou seja, o conteúdo não encosta diretamente na borda[...] -->

#### 1. `colspan` (Column Span)

* **O que faz:** Define quantas colunas uma única célula deve ocupar.
* **Na página web:** Usei `colspan="2"` na célula da imagem de capa. Isso permite que a imagem da capa ocupe o espaço de mais de uma coluna acima tanto do "Menu" quanto da "Sinopse", criando um cabeçalho.

#### 2. `align`

* **O que faz:** Controla o alinhamento **horizontal** do conteúdo dentro da célula (esquerda, centro ou direita).
* **Na página web:** Usei para deixar o título principal e a imagem da capa (`align="center"`) centralizados certinho.

#### 3. `valign` (Vertical Align)

* **O que faz:** Controla o alinhamento **vertical** do conteúdo dentro da célula (topo, meio ou base).
* **Na página web:** Usei `valign="top"` na coluna do Menu. Sem isso, se a sinopse fosse muito longa, o menu ficaria "flutuando" no meio da altura da página. Com o `top`, ele fica fixo no começo da célula.

#### 4. `cellspacing`

* **O que faz:** Define o espaço **entre** as células da tabela (o "vão" entre as bordas).
* **Na página web:** Serve para dar um respiro entre as divisões da tabela, evitando que as colunas fiquem coladas umas nas outras.

### 5. `cellpadding`

* **O que faz:** Define o espaço **interno** da célula (a distância entre a borda da célula e o conteúdo dentro dela).
* **Na página web:** É o que evita que o texto encoste na borda da tabela, criando uma "margem interna" que torna a leitura muito mais confortável e intuitiva.
