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
           return (income * 0.20)
       }

           tax(1000);
           //200

Como podemos ver, um exemplo simples. Toda a operação se baseia em dados pré-definidos dentro do escopo da função, mas podemos fazer a mesma operação de uma maneira "impura":

    const rate = 0.375
    function tax(income, rate){
        return (income * rate)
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

## Map, Reduce, Filter

Os métodos _map_, _reduce_ e _filter_, são algumas das ferramentas que a programação funcional do JavaScript nos possibilita. Com ela, podemos realizar operações sem modificar as estruturas de uma array. Isso nos dá várias possibilidades, podendo selecionar, ou dividir, ou até mesmo, cortar algumas opçōes sem comprometer a estrutura original da array.
Dado um conjunto de dados, como:
const players = [
{
name: 'Neymar',
valueMarket: 100,
birthYear: 1992,
},
{
name: 'Rodrygo',
valueMarket: 35,
birthYear: 2001
},
{
name: 'Cássio',
valueMarket: 2,
birthYear: 1987
},
{
name: "Vinicius Jr",
valueMarket: 40,
birthYear: 2000
}
]

Dado esse array de jogadores, vamos manipulá-lo:

## Filter

    const idadeMin = players.filter(player => (player.birthYear > 1999));
    console.log(idadeMin)
    //[
        {
            name: 'Rodrygo',
            valueMarket: 35,
            birthYear: 2001
        },
        {
            name: "Vinicius Jr",
            valueMarket: 40,
            birthYear: 2000
        }
    ]

O método console.log() só retornará os jogadores nascidos após os ano de 1999, filtrando assim, o array e criando um novo, sob nome de idadeMin.

## Map

const nome_idade = players.map((player) => {
`${player.name}` + ' - ' + `${player.birthYear}`;
});
console.log(nome_idade);
//[
'Neymar - 1992',
'Rodrygo - 2001',
'Cassio - 1997',
'Vinicius Jr - 2000'
]

Assim, o .map percorre toda a array e cria uma nova utilizando de atributos dos objetos, mapeando somente aquilo que é pedido e retornando uma string para cada objeto contida nela.

## REDUCE

const valorMercadoTotal = players.reduce((resultado, atual) => {
return(resultado + atual.valueMarket);
}, 0)

console.log(valorMercadoTotal)
//177

## HOOKS

No React, podemos citar a existência dos famosos _Hooks_, um paraíso na terra para quem utiliza a programação funcional. Com eles, podemos manipular os estados dos componentes (que basicamente são funções), além de utilizar do conceito de desestruturação nos mesmos.
A diminuição de uma sintaxe repetitiva acaba por facilitar a leitura do código e maior sobrevida para os pulsos dos programadores (rs), como no exemplo abaixo:

    const aluno = {
        nome: 'Antonio Luiz',
        ra: '12434',
        cpf: '32323202932',
        curso: 'Ciência da Computação'
    }

 Sem utilizar da desestruturação, para imprimirmos, será assim: 
     console.log(aluno.nome);
     console.log(aluno.ra);
     console.log(aluno.cpf);
     console.log(aluno.curso);

    Se utilizarmos, bastaria fazer assim:

    const {nome, ra, cpf, curso} = aluno;
    console.log(nome)
    console.log(ra)
    console.log(cpf)
    console.log(curso)

Sobre os hooks, devemos citar a existência de estados no React, onde podemos alterar de acordo com nossa vontade.

Caso precisemos criar uma array vazia, que recebe vários objetos de um banco de dados, poderiamos criar um useState para manipular:
const [produtos, setProdutos] = useState([]);

A cada utilizacao do useState, o setProdutos incluirá dentro de produtos a informação.

## CONCLUSŌES

Dito isso, temos aqui um artigo bem simples sobre a programação funcional, um paradigma em alta e com bastante modularização e capacidade de ser reutilizado, além na diminuição considerável da sintaxe.
De início, se mostra bastante complicado, estranho, pois o costume da utilização de classes se torna mais lógico dada a proximidade com a vida real. Porém, com o tempo, percebemos que passa a programação funcional, na verdade, ocupa bem menos tempo e linhas de código.
