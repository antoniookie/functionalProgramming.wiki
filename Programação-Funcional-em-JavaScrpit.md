# Programação Funcional - Conceitos:

## O que é programação funcional?

É um **paradigma** de linguagem de programação onde **funções** ditam o ritmo e a estrutura do código.
Além disso, podemos considerar como um estilo de programar ou um mindset que busca seu objetivo, no caso executar algo via código, através de **funções**.
Baseado no uso de funções, entende-se que a reusabilidade das mesmas, pode ser aplicada no conceito de DRY _(dont repeat yourself)_, que busca uma maior simplicidade e menos escrita de um código.
Pessoalmente, sou mais familiarizado com a Programação Orientada a Objetos, que busca trazer a vida real ao seu código, utilizando do conceito de Classes, Métodos, atributos e instâncias.

## Programação funcional em JavaScript

O JavaScript, originalmente baseado em orientação á objetos acabou se tornando uma base excelente para a programação funcional, com uma série de adaptações e mudanças que nos permitem utilizar ambos os paradigmas.
Uso diariamente um framework de JavaScript chamado React.JS, que é um excelente exemplo de como o mesmo se adaptou á programação funcional, buscando maior simplicidade e reutilização de códigos, justificando o seu foco, que é a criação de componentes, que são baseados em funções.
Em um exemplo mais claro, podemos passar uma _array_ de objetos cujo cada um deverá renderizar uma estrutura, vejamos:

    const players = [
            {
                name: 'Neymar',
                position: 'Left-wing',
                age: 28,
                club: 'PSG',
            },
            {
                name: 'Giuliano',
                position: 'Central Midfielder',
                age: 32,
                club: 'Corinthians'
            },
            {
                name: 'Gabriel Barbosa',
                position: 'Striker',
                age: 24,
                club: 'Flamengo'
            }

]

        export const PlayersList = (props) => {
            return(
                <>
                    <ul>
                        {players.map(player, index) => {
                            return(
                                <>
                                <li>
                                    <h1>{player.name} - {player.age} - {player.positon} - {player.club}</h1>

                                </li>
                                </>
                            )
                        }}
                    </ul>
                </>
            )
        }
    `

Nesse caso, estamos utilizando uma função do JavaScript chamada _map_. Ela destrincha cada estrutura dentro de um _array_, criando para cada um uma estrutura chamada _product_ e nesse caso, retorna para cada _product_, baseada em seus parâmetros, um _list item_ que retorna os dados desse objeto.
Em outros paradigmas, utilizaríamos estruturas como while, ou o for, o que tomaria bastante de nosso código.
Em outras palavras, criamos uma função chamada _PlayersList_, que recebe como parâmetro _props_, o que indica que a mesma necessitará de alguma estrutura fora de seu escopo para funcionar.
Dentro dela, ela retorna uma _ul_ que renderiza cada objeto da _array players_ e seus atributos.

Esse é um dos inúmeros exemplos que poderíamos usar na programação funcional. Neste caso, poderia repetir quantas vezes quiser esta função, como componente, e passando listas ou arrays diferentes, codificando a mesma uma vez só.

## Bases da Programação Funcional

Iremos ver alguns dos conceitos mais importantes da programação funcional, buscando assim, uma maior familiaridade com o paradigma.

### Funcões puras

As funções puras são aquelas cujo sua estrutura não depende de dados externos, como:

- variaveis
- constantes
- métodos
- E assim, seu output depende somente de seu input, de modo que, assim, todas as vezes que inserirmos o mesmo input, sempre resultará na mesma coisa. Como exemplo, podemos citar:

        function tax(income){
           return (tax * 0.20)
       }

           tax(1000);
           //200

Como podemos ver, um exemplo simples. Toda a operação se baseia em dados pré-definidos dentro do escopo da função, mas podemos fazer a mesma operação de uma maneira "impura":

    const rate = 0.375
    function tax(income, rate){
        return (income \* rate)
    }

    tax(3000, rate)
    //1125

Nela, se recebe dois parâmetros, sendo que um é uma variável global e fora do escopo da função, se tornando impura.

### Funções de ordem maior

    Na programação funcional, podemos citar também as chamadas *high order functions*, que são funções que podem receber outras funções dentro de seu escopo.
    Elas se tornam primordiais ao passo que a programação funcional utiliza do conceito de reusabilidade, sendo assim, podem ser incluídas dentro dela as mais diversas funções, se tornando as chamadas callback.
    Quando se engloba funções dentro de funções, percebemos que o código fica bem mais limpo, menos repetitivo e mais abrangente.


    function puppyName(name){
        return "O seu animalzinho se chama" + name;
    }

    function puppyInfo(age, name){
        return puppyName(name) + "" + "e possui ${age} anos.";
    }

    function puppyType(type, name){
        return puppyName(name) + " " + "e é da raça ${type}. ";
    }

    puppyInfo(3, "Pipo");
    // O seu animalzinho se chama Pipo e possui 3 anos.
    puppyTipe("Husky", "Toto");
    // O seu animalzinho se chama Toto e é da raça Husky.

Na função acima, buscamos exemplificar da maneira mais simples essa utilização, onde reutilizamos puppyName dentro de puppyInfo. Podendo reutilizar de várias outras maneiras, como em puppyType.
