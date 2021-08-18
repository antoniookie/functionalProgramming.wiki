# Programação Funcional - Conceitos:

## O que é programação funcional?

É um **paradigma** de linguagem de programação onde **funções** ditam o ritmo e a estrutura do código.
Além disso, podemos considerar como um estilo de programar ou um mindset que busca seu objetivo, no caso executar algo via código, através de **funções**.
Baseado no uso de funções, entende-se que a reusabilidade das mesmas, além do conceito de DRY _(dont repeat yourself)_, que busca uma maior simplicidade e menos escrita de um código.

## Programação funcional em JavaScript

Uso diariamente um framework de JavaScript chamado React.JS, que é um excelente exemplo de como o mesmo se adaptou á programação funcional, buscando maior simplicidade e reutilização de códigos, justificando o seu foco, que é a criação de componentes, que são baseados em funções.
Em um exemplo mais claro, podemos passar uma _array_ de objetos cujo cada um deverá renderizar uma estrutura, vejamos:
`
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
