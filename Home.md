# Caderno Python
Este é o exemplo de código em python para exibir uma mensagem na tela:

`print("Olá Mundo")`

Nenhum sistema operacional Windows ou interpretador Python deve ser instalado para que possa ser utilizado, nos sistemas operacionais derivados de Linux na sua maioria já vem com o interpretador Python instalado por padrão, no macOS também. Para saber se o interpretador Python está instalado e qual sua versão utilize o comando a seguir:

`python --version` 

Caso não tenha o interpretador Python instalado, faça a instalação, é um pré-requisito para poder construir programas e scripts em Python.

Para entrar no prompt de comando do windows devo digitar cmd na barra de pesquisa do windows:

`cmd`

Para entrar no prompt do python digite python:

`python`

Para sair do prompt do python digite:

`exit()`

Para mostrar um bloco de codigo o python utliza a identaçao em outas linguagens eles utilizam {} ja no python utilizasse o `TAB`
ex:
if 5>2:
    print("cinco é maior que cinco")

## 2-Exercicio de programaçao
1 - Faça um programa que receba a como entrada dois números inteiros e faça a multiplicação entre esses dois números
 Resposta:
https://github.com/kekeldaquebrada/caderno-da-kekel/blob/main/winxclub/multiplicador.py

`num1=input("digite um numero:")`
`num2=input("digite outro numero:")`
`x=int(num1)`
`y=int(num2)`
`resultado=x*y`
`print(resultado)`

2.2 - Faça um programa que pergunte ao usuário sua idade, o programa responda se ele é de maior ou menor de idade

resposta:
https://github.com/kekeldaquebrada/caderno-da-kekel/blob/main/idade.py

`print("Qual sua idade?")`
`idade=input() `
`x=int(idade)`
`if x >=18:`
    `print("Voce é maior de idade")`
`if x <18:  `
    `print("Voce é menor de idade")  `

## 3 - Jogo RENPY
Perguntas:

3.1 - O que é RENPY?

R:O Ren'Py Visual Novel Engine é uma ferramenta ([motor de jogo]de construção de jogos que facilita a criação de [visual novels], um subgênero de jogos de aventura, onde o jogador assume o lugar do personagem principal, cuja, interações se dão mais por escolhas narrativas.

3.2 - Como feito para instalar e criar um novo jogo no RENPY?

R:Pesquisar o site renpy no google e fazer downlond do aplicativo, para criar o jogo é necessário a criação de um novo projeto escolhendo as opções de estilização do site, após isso é preciso colocar a pasta na qual contem os códigos do jogo no vs code para poder programa-lo assim definindo os personagens, imagens, musicas, cenário e falas. 

3.3 - Qual o comando para criar um novo personagem?

R:` define e = Character("Natally")`

3.4 - Como exibir a fala do personagem?

R: `Label start`
 `e "Você acabou de criar um jogo RENPY"`

## 4 - Menu interativo RENPY

4.1 - Como Criar um menu interativo na Engine RENPY?

R:Primeiro temos que decidir a pergunta a ser feita, depois disso determinar as respostas, uma para sim e outra para não, após isso colocar aas ações a serem feitas depois da decisão tomada. A seguir um exemplo do codigo. 
`menu:`

    `"Não vou matar aula.":`
        `jump aula1`

    `"Sim,vamos vai ser legal.":`
        `jump aula2`

   
`label aula1:`

    `b "Eu não faço essse tipo de coisa."`

    `jump marry`

`label aula2:`

    `b "Para onde iremos ir? O que vamos fazer?."`

    `jump marry`

`label marry:`

    `b "De qualquer modo é melhor ir para a aula"`


## 5 - Exercícios Python
5.1 - Faça um programa que pergunte o nome do usuário e responda o usuário com: Seja bem vindo[nome do usuário].
R`:nome=input ("Qual seu nome?")`
`print ('Seja bem vindo/a, ' + nome)`

5.2 - Faça um Programa que peça a temperatura em graus Fahrenheit, transforme e mostre a temperatura em graus Celsius.

C = 5 * ((F-32) / 9).
`f=input ("Qual a temperatura em °F?")`
`x=float(f)`
`print(x)`
`c= 5 * ((f-32) / 9)`
`print (c)`

5.3 - Faça um programa que peça para o usuário digite uma letra e verifique se a letra é vogal ou consoante

`letrinha= input ("Digite uma letra:")`
`print("Voce digitou", letrinha)`
`if letrinha=="a":`
    `print ("Voce digitou uma vogal")`
`elif letrinha=="e":`
    `print("voce digitou uma vogal")`
`elif letrinha=="i":`
    `print ("Voce digitou uma vogal ")`
`elif letrinha=="o":`
     `print ("Voce digitou uma vogal ")`
`elif letrinha=="u":`
     `print ("Voce digitou uma vogal ")`
`else:`
    `print ("Voce digitou uma consoante")`