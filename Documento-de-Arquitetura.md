|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|25/09/2019|0.1|Criação do documento base|Matheus Clemente|
|17/11/2019|0.2|Tecnologias, referências e pequenas correções|Matheus Clemente|
|21/11/2019|0.3|Adição do tópico 4 (caso de uso) e respectivo diagrama|Matheus Clemente|
|24/11/2019|1.0|Especificações de caso de uso|Matheus Clemente|
|27/11/2019|1.1|Complementação do documento|Filipe Machado|
---

# Documento de Arquitetura

## 1. Introdução

### 1.1. Finalidade

<p>
Este documento visa esclarecer as decisões arquiteturais tomadas em relação ao sistema a ser produzido. Nele, procura-se ilustrar detalhes do modelo de arquitetura de software utilizado no desenvolvimento da aplicação.
</p>


### 1.2. Escopo

<p>
Este documento de arquitetura retrata o modelo arquitetural implementado no desenvolvimento do projeto "Recomendação de Matrícula", uma extensão para o navegador Google Chrome para recomendação de matérias na plataforma Matrícula Web, com intuito de auxiliar alunos na elaboração de suas grades horárias.
</p>


### 1.3. Definições, acrônimos e abreviações

|Sigla|Significado|
|----|------|
|HTML|Hypertext Markup Language (Linguagem de Marcação de Hipertexto)|
|CSS|Cascading Style Sheets (Folhas de Estilo em Cascata)|
|API|Application Program Interface (Interface de Programação de Aplicativos)|
|||


### 1.4. Referências

Develop Extensions - Google Chrome. Disponível em: <https://developer.chrome.com/extensions/devguide>. Acesso em: set/2019.


### 1.5. Visão geral

<p>
O presente documento descreve detalhadamente as características de arquitetura de software escolhidas pela equipe.
</p>

## 2. Representação da arquitetura
### 2.1 Diagrama de relações
![Diagrama de relações da arquitetura](https://i.imgur.com/UoeLLqi.png)

<p>
O usuário interage primariamente com o site Matrícula Web, que tem sua interface alterada em pontos chave, através da extensão. O programa, por si, comunica-se com a interface HTML do site e apresenta os dados da mesma de forma personalizada ao usuário.
</p>

### 2.2 Tecnologias 
#### 2.2.1 React (16.12.0)
<p>
Biblioteca JavaScript dedicada à criação de interfaces de usuário interativas. 
</p>

#### 2.2.2 Git (2.20.1)
<p>
Ferramenta de controle de versão de arquivos.
</p>

#### 2.2.3 Python (3.8.0)
<p>
Usado para script de automação de build.
</p>

#### 2.2.4 Browserify (15.1.0)
<p>
Ferramenta JavaScript que permite programar módulos no estilo NodeJS para uso no navegador.
</p>

#### 2.2.5 jQuery (3.4.1)
<p>
Biblioteca de funções JavaScript que interage com o HTML.
</p>

#### 2.2.6 Chrome APIs

##### Chrome Storage

O presente documento busca explanar a organização da persistência de dados pelo <strong>chrome.storage.local</strong>

A API chrome storage salva os dados de forma semelhante ao formato <strong>JSON</strong>

A pesistência do projeto fica salva da seguinte forma atualmente:

```js
status : {
    quadroResumo : true,
    requisitos : false,
    historico : false
}
materias : [{
    codigo : "codigo da matéria",
    aprovado : true,
    podeSerFeita: false,
    requisitos: []
}]
```

<strong>status</strong> indica qual das operações de leitura e salvamento de dados foi feita:

- null = nenhuma leitura realizada
- Assim que o <strong>quadro resumo</strong> é lido, os valores iniciais são configurados como mostrados acima.

<strong>materias</strong> é um vetor com as propriedades descritas acima:

- <strong>codigo</strong> indica o código da matéria
- <strong>aprovado</strong> indica se a matéria foi feita ou está sendo feita(true), senão(false)
- <strong>podeSerFeita</strong> indica se a matéria atende aos pré-requisitos e pode ser pega
- <strong>requisitos</strong> é um vetor que indica todos os pré-requisitos da matéria, salvo da seguinte forma:

    Para exemplificar, usaremos a matéria Fundamentos de Arquitetura de Computadores(FAC) que tem como pré-requisitos Sistemas Digitais 1(SD) OU Teoria de Eletrônica Digital 1(TED) E Prática de Eletrônica Digital 1(PED)

    > SD OU TED E PED

    Os conectores lógicos E e OU são importantes. 

    Todas as matérias conectadas por um E precisam ser feitas, neste caso, TED e PED devem ser feitas para que FAC possa ser cursado.

    O conector OU separa as matérias em grupos, ou seja, se a pessoa fizer SD, ela poderá cursar FAC sem ter feito as outras duas e vice-versa.

    Dessa forma o vetor do exemplo de requisitos fica salvo da seguinte forma:

    ```js
    requisitos = [["Código_SD1"], ["Código_TED", "Código_PED"]] 
    ```
    Dentro dos requisitos são criados vetores internos aos quais salvam separam todos os conectados com OU. Todos os conectados com E são colocados dentro do mesmo vetor. 

##### Acesso aos elementos e salvamento

Para acessar os elementos do Chrome.storage, deve-se usar o método get:

```js
    chrome.storage.local.get(["status", "materias"], function(result){
        result.status;             //retornará o número atual do status
        result.materias;           //retornará um Array com todas as materias
        result.materias[i];       //retornará o elemento i das matérias
        result.materias[i].codigo;//retornará o código do elemento i
    })
```

Para salvar novos elementos na persistência, usa-se o método set:
    
```js
    chrome.storage.local.set({
            status : 1,
            materias : index   //index neste caso é o objeto que contém o Array com todas as matérias
        }, function(result){
            console.log("materias salvas");
        })
```

Dependendo da implementação, pode ser interessante limpar a memória e re-fazer a leitura dos dados. Para limpar a memória usa-se o método clear:

```js
    chrome.storage.local.clear();
```


## 3. Objetivos e restrições da arquitetura

<p>
A seguir, estao listadas objetivos e restriçÕes do sistema relevantes à arquitetura:

- A aplicação, por se tratar de uma extensão para navegador, necessita obrigatoriamente que o usuário utilize o referido navegador (Google Chrome Versão 77.0.3865.90).
- Funciona exclusivamente no site Matrícula Web, além de depender dos dados providos por ele.
 </p>

 ## 4. Visão de casos de uso
 ### 4.1 Diagrama de caso de uso
![Diagrama de caso de uso](https://i.imgur.com/497Hh6k.png)

 ### 4.2 Especificações dos casos de uso

 |Casos de Uso|Ator|Descrição|
 |---|---|---|
 |UC01 - Acessa MatriculaWeb|Estudante|Usuário entra com seu login e senha na sua conta do MatriculaWeb. Passo necessário para acessar quaisquer dados|
 |UC02 - Acessa Quadro Resumo|Estudante|Usuário abre a página do quadro resumo para que a extensão acesse dados do fluxo do curso do aluno|
 |UC03 - Acessa Histórico Escolar|Estudante|Usuário acessa a página do histórico escolar para que a extensão acesse o histórico de matérias cursadas, e número de reprovações|
