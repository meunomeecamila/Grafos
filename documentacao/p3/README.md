# 🕸️ Grafos -> Prova 03

## Observações 
- A definição utilizada nesse documento é a do professor Silvio.

## Grafos Planares e Duais
**Grafos planares** são grafos não-direcionados em que é possível achar uma forma de desenhar (topologia) em que as arestas não se cruzem. Neles, é possível termos faces, formadas por arestas. Vale lembrar que a parte de fora também conta como uma face!  

![img01](image.png)

O grafo acima, por exemplo, possui 4 faces: 
- B,A,C
- A,C,E
- A,D,E
- A,B,C,D,E (externa)

**Grafos duais** são gerados a partir de grafos planares. Neles, cada face representa um vértice, e as arestas são as faces que compartilham de uma aresta no grafo planar. Se uma face no grafo planar (vértice no grafo dual) "encosta" mais de uma vez em outra face, esses dois vértices têm duas conexões no grafo dual (arestas paralelas).   

Considerando o mesmo grafo da imagem acima, seu grafo dual fica: 

![img02](image-1.png)

Note que F0 e F1, assim como F0 e F2, tem duas conexões (arestas). Isso porque suas faces no grafo planar se encontram em dois lados distintos. 

---

## Grafos Não-planares
Mas... e se não existir uma forma de desenhar um grafo isomorfo ao que eu tenho sem cruzamento de arestas? Chamamos eles de não-planares! Nesse caso, eles não têm grafo dual. :(   

Existem dois grafos não-planares muito famosos: O grafo completo K5, com menor número de vértices possível para um grafo não planar (5V, 10E) e o K3,3, um grafo bipartido, com o menor número de arestas para um grafo não planar (6V, 9E). Usamos eles para provar a planaridade dos grafos. Ou nesse caso, a não-planaridade.    

![img03](image-2.png)

### Fórmulas de planaridade
A partir de n − m + f = 2, podemos concluir duas fórmulas: 
n = vértices
m = arestas
f = faces 

- m ≤ 3n − 6, em grafo simples, com n ≥ 3
- m ≤ 2n − 4, em grafo simples, com n ≥ 3 e sem triângulos (todo bipartido serve)

Se a fórmula respectiva for falsa, com certeza não é planar.   
Se for verdadeira, não podemos afirmar nada.   
**Obs:** não usamos n − m + f = 2 como teste, apenas para encontrar a quantidade de faces.   


---

## Homeomorfismo e teoremas
O **homeomorfismo** é uma série de operações em grafos homeomórficos (parecidos) que nos leva a dois grafos isomórficos, isto é, praticamente idênticos! Grafos isomórficos podem ter topologias (formas de desenhar) diferentes, mas têm a mesma quantidade de vértices, arestas, componentes, sequências de graus, e tudo isso!   

### Teorema de Kuratowski
Se em um subgrafo homeomórfico encontrarmos o K5 ou K3,3, podemos afirmar que o grafo inicial é não-planar, pois se há qualquer subgrafo não-planar dentro dele, ele também não é planar.  
**Obs:** o mesmo não vale para ser planar! Aí tem que encontrar o desenho mesmo :)

### Teorema de Wagner
Se ao aplicar essas operações acharmos um grafo isomorfo ao K5 ou K3,3, o grafo original é não-planar.   

Camila, mas você fala e fala dessas operações... cadê elas?    
Bom, essas são as operações que temos. Podemos usar apenas uma, ou várias.   

- *Subgrafo:* apagar arestas ou vértices. Se o grafo fosse planar, qualquer pedaço dele também seria.
- *Suavização:* um vértice de grau 2 é só um “ponto no meio” de uma aresta; tire-o e ligue os dois vizinhos. Não muda a planaridade.
- *Subdivisão:* o contrário: coloca um vértice no meio de uma aresta. Também não muda a planaridade (o K3,3 subdividido continua não planar).
- *Contração (fusão):* junta as duas pontas de uma aresta num vértice só, com os vizinhos dos dois. Contrair um grafo planar dá outro planar. Se depois disso sobrar um K5 ou um K3,3, o grafo original não é planar (Kuratowski e Wagner).

Vamos para um exemplo de cada?  

### Subgrafo
![img04](image-3.png)

Considerando o subgrafo acima, se removermos os vértices F,G e C, com as arestas que os acompanham, teremos um K5 bonitinho. Logo, se há um subgrafo K5, o grafo inicial não é planar.    

### Suavização
![img05](image-4.png)

Se suavizarmos o vértice F (que tem grau dois), ou seja, removermos ele e conectarmos E e G, teremos o próprio K3,3. Logo, se há um grafo que a partir de uma suavização vira um grafo não-planar, o grafo inicial não é planar.  
**Obs:** aplicamos suavização apenas com grau 2. Então você já pode eliminar essa opção caso não tenham vértices com esse grau.   

### Subdivisão
![img06](image-5.png)

Mesmo com esse vértice G, o grafo continua sendo não-planar. Até porque se fizemos uma suavização, temos o K3,3. 

### Contração (fusão)
![img07](image-6.png)

Essa é minha preferida! Se fundirmos os vértices G com C e os vértices F e B, teremos o K5!   

Agora, vamos ver algumas outras coisas legais que podemos fazer com grafos? 

---

## Widest Path e Fluxo máximo
Imagine que você precisa transportar uma carga através de caminhões largos, sendo cada vértice um ponto de apoio, as arestas as estradas e o peso das arestas, a carga máxima possível de transportar sem aquela estrada ficar perigosa.       
Problemas de fluxo (muitas vezes ligados ao transporte, como o trânstito) podem ser mapeados usando o **fluxo máximo**.  
Nesse caso, consideramos que a carga total que queremos que seja transportada pode ser dividida em lotes menores, e criamos esse passo a passo através de um grafo.    

### Passo a passo

![img08](image-7.png)

No caso acima, por exemplo, vamos supor que estamos querendo enviar do destino inicial A até C. Se a carga não pudesse ser dividida, teríamos que escolher o caminho com o maior menor número, pois ele é nosso limite inferior (widest path). Mas, no nosso problema, dividimos a carga. O passo a passo fica:   
- Seleciona um caminho de S para T 
- Transporta por ele a quantidade de carga da menor aresta
- Modifica as arestas
- Seleciona outro caminho e repete até não existir caminho de S para T

Replicando a ideia no exemplo acima, ficaríamos com: 

### Passo 01
Escolhendo o caminho A -> B -> C conseguimos mandar 3   

![img09](image-8.png)

Mudamos a direção das arestas para representar as arestas que já foram utilizadas. Também podemos dividir em duas, caso seja necessário.   

### Passo 02
Escolhendo o caminho A -> D -> C conseguimos mandar 5

![img10](image-9.png)

### Passo 03
Ainda sobra um caminho: A -> B -> D -> C, onde conseguimos mandar 1 

![img11](image-10.png)

Agora, utilizamos todos os caminhos e não há mais caminho de S (nesse caso A) para T (nesse caso C). Isso significa que enviamos o nosso fluxo máximo. O fluxo máximo será a quantidade de arestas que chegam em S = a quantidade de arestas que saem de T = 9.   
**Obs:** vale lembrar que a ordem da escolha dos caminhos não afeta :)   

Agora, vamos para alguns conceitos: 
- O S é chamado de fonte, de onde parte o fluxo
- O T é chamado de destino ou sumidouro, até onde chega o fluxo
- Existem dois grafos: o grafo acima é o residual, que mostra o caminho de aumento
- Também existe o grafo de fluxo, que mostra as frações de fluxo/capacidade, isto é, quem realmente foi / todo mundo 
- Todos seguem o *princípio da conservação*: tudo que chega num vértice intermediário deve sair dele. Não tem perda ou ganho de carga durante a execução. 

Esses problemas apenas são resolvidos se o grafo tem raiz e anti-raiz. E APENAS uma. Logo, se não tiver, podemos criar vértices artificiais que façam esse papel e tenham peso infinito, pra não interferirem na escolha do limite inferior. 

### Teorema do corte mínimo para fluxo máximo
O teorema do fluxo máximo e corte mínimo afirma que, em uma rede de fluxo com uma origem s e um destino t, a quantidade máxima de fluxo que pode ir de s até t é exatamente igual à menor capacidade total de um corte que separa s de t.   
**Em resumo: fluxo máximo = capacidade do corte mínimo**   

---

## Maximização
Se tivermos algum problema em que precisemos definir grupos e maximizar as escolhas, podemos modelar usando fluxo máximo.    
**Exemplo:** Separar duplas formadas por um aluno e por um professor com interesse mútuo em uma mesma disciplina para serem orientados e orientadores.   

Para modelar usando **fluxo**, nós temos que: 
- Criar uma fonte e um destino e criar arestas que conectem a fonte e o destino ao grafo original
- Transformar o grafo em um problema direcionado (já que fluxos são direcionados) criando direção de S para T para as arestas
- Definir pesos 1 para todos as arestas, limitando assim a criação de pares. Se colocássemos infinito, poderíamos criar mais que um par. 

---

## Matching
Matching é um subgrafo de G em que duas arestas não podem ser adjacentes. Esse problema pode ser resolvido de forma trivial, apenas escolhendo uma aresta. Porém, se queremos maximizar a cardinalidade, não fica tão trivial assim.   
Matching em bipartidos é tranquilo.

![img12](image-11.png)

Para resolver problemas de matching em grafos bipartidos, podemos modelar como um fluxo máximo. Para isso, seguimos o mesmo raciocínio da maximização, já que o grafo de matching também é não-direcionado.   

## Conjuntos independentes e outras propriedades 

![img13](image-12.png)

### Conjuntos independentes 
Conjunto de vértices que induzem a um subgrafo nulo. Ou seja, não há arestas entre eles.    
A ideia é achar o máximo possível   
No caso do desenho acima, pode ser {f,d,b,g} ou {f,g,e,b}   

### Cobertura de vértices 
Conjunto de vértices que são vizinhos de todas as arestas.    
A ideia é achar o mínimo possível   
No caso do desenho acima, pode ser {a,c,d} ou {a,c,e}   

### Clique
Conjunto de vértices que induzem a um subgrafo completo.    
A ideia é achar o máximo possível   
No caso do desenho acima, pode ser {a,b,c}   

### Conjunto dominante
Conjunto de vértices que são vizinhos de todos os vértices.    
A ideia é achar o mínimo possível   
No caso do desenho acima, pode ser {a,c}   

**Observações:**   
Os exemplos que eu dei acima são encontrando o máximo (maior cardinalidade) e o mínimo (menor cardinalidade). Mas também temos as ideias de **maximal** (não é possível incluir mais nenhum elemento de forma a manter a propriedade) e **minimal** (não é possível excluir nenhum elemento de forma a manter a propriedade).   
Muitos algoritmos encontram respostas maximais ou minimais apenas. Então, não são ótimos.   

### Resumo
- **Conjunto independente:** vértices que **não são vizinhos** entre si.
- **Cobertura de vértices:** vértices que, juntos, **tocam todas as arestas**.
- **Clique:** vértices que são **todos vizinhos** entre si.
- **Conjunto dominante:** todo vértice do grafo **está no conjunto ou é vizinho** de alguém dele.
- **Matching (emparelhamento):** arestas que **não compartilham vértices**.
- **Grafo complementar:** os mesmos vértices, com **as arestas trocadas**: onde tinha aresta não tem mais, e onde não tinha passa a ter.

> **Maximal:** não dá para colocar mais ninguém. **Máximo:** é o maior de todos.
> **Minimal:** não dá para tirar ninguém. **Mínimo:** é o menor de todos.

### Um algoritmo para todos

Se eu sei achar o **conjunto independente**, também sei achar:
- **A cobertura:** são os vértices que **sobraram**.
- **A clique:** acho o conjunto independente do **grafo complementar**. Esses mesmos vértices formam uma clique no grafo original.
O caminho inverso também funciona: sabendo achar qualquer um dos três, acho os outros dois.
⚠️ **O conjunto dominante fica de fora.** Não dá para achá-lo só com essas trocas.  

### Relações
01. Os vértices que ficam fora de um conjunto independente formam uma cobertura, e vice-versa. Logo, maior conjunto independente + menor cobertura = total de vértices. Isso vale quando a cobertura é **o que sobrou** do independente. Se eu escolher os dois separadamente, eles podem até ter vértices em comum.   

02. Uma clique no grafo é um conjunto independente no complementar, com os mesmos vértices. Isso porque uma clique é um grafo completo, tendo assim seu grafo complementar como nulo. 

03. Os vértices que ficam fora de uma clique formam uma cobertura no complementar. Isso porque no grafo complementar não existe nenhuma aresta entre os vértices da clique e, assim, toda aresta tem pelo menos uma ponta do lado de fora.

04. Todo conjunto independente maximal também é dominante, mas nem todo conjunto dominante minimal também é independente. Se eu tenho apenas vértices que não são vizinhos no meu C.I, isso signfica que os vértices que ficaram de fora já são vizinhos de alguém, obrigatoriamente. E logo o meu C.I alcança todos os vértices (C.D). Lembrando para casos maximais!

---

## Coloração 
A coloração pode ser usada para resolver diversos problemas, em que temos que separar grupos de vértices ou arestas que não podem ser coloridos da mesma cor. Normalmente, vizinhos.   

Se quisermos usar as propriedades vistas acima, podemos fazer algumas conclusões:
- Os vértices de uma mesma cor sempre formam um conjunto independente. Isso porque vizinhos (que compartilham arestas) não podem ter a mesma cor. 
- Preciso de pelo menos tantas cores quantos são os vértices da maior clique. Isso porque a clique é um grafo completo, e em grafos completos a quantidade de cores é a quantidade de vértices. Esse é o nosso **limite inferior**. 

Mas, e o limite superior?   
Ele depende do maior grau do grafo, sendo a quantidade de cores <= maior grau + 1.    
Quando chega em um vértice, ele tem no máximo o maior grau de vizinhos já coloridos, que bloqueiam no máximo o valor do maior grau de cores. Com maior grau + 1 cores, sempre sobra uma.   
É importante ressaltar que esse é o teto, não o valor exato. E é atingido no grafo completo e no ciclo ímpar. Em qualquer outro grafo conexo, vale o maior grau no máximo.   

Em grafos planares, o limite superior é 4. Esse é o Teorema das Quatro Cores, e não existe uma demonstração curta dele. Ele só foi provado em 1976, com um computador verificando quase 2 mil casos.   
