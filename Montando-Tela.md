## Baixe o código inicial (opcional)
Se você **NÃO** estiver continuando a etapa anterior, poderá baixar o código inicial desta etapa abaixo. Isso configura o diretório de forma que seja idêntico ao resultado da etapa anterior.

`git checkout passando-propriedades`

Novamente, isso **NÃO** é necessário se você acabou de terminar a etapa anterior.

## Passos


1. Arquivo: `src/Componentes/ItemFilme.js`
```javascript
import {
    Button,
    Item,
} from 'semantic-ui-react'

// Recebendo as propriedades
function ItemFilme({ imgUrl, titulo, ano }) {
    return (
        <Item>
            {/* Utilizando as propriedades recebidas na exibição do componente */}
            <Item.Image
                size='tiny'
                src= {imgUrl} 
            />
            <Item.Content>
                <Item.Header>{titulo}</Item.Header>
                <Item.Meta>Ano: {ano}</Item.Meta>
                <Item.Extra>
                    <Button.Group>
                        <Button icon="star outline" />
                        <Button icon="star outline" />
                        <Button icon="star outline" />
                        <Button icon="star outline" />
                        <Button icon="star outline" />
                    </Button.Group>
                </Item.Extra>
            </Item.Content>
        </Item>
    )
}

export default ItemFilme;
```

2. Arquivo: `src/Componentes/ListaFilmes.js`
```javascript
import {
    Item,
    Segment,
} from 'semantic-ui-react'

import ItemFilme from './ItemFilme'

function ListaFilmes() {
    return (
        <Segment>
            <Item.Group divided>
                {/* Passando os valores para as props de ItemFilme */}
                <ItemFilme
                    titulo="The Avengers"
                    imgUrl="https://m.media-amazon.com/images/M/MV5BNDYxNjQyMjAtNTdiOS00NGYwLWFmNTAtNThmYjU5ZGI2YTI1XkEyXkFqcGdeQXVyMTMxODk2OTU@._V1_.jpg"
                    ano="2012"
                />
                {/* Passando os valores para as props de ItemFilme */}
                <ItemFilme
                    titulo="Avengers: Endgame"
                    imgUrl="https://m.media-amazon.com/images/M/MV5BMTc5MDE2ODcwNV5BMl5BanBnXkFtZTgwMzI2NzQ2NzM@._V1_.jpg"
                    ano="2019"
                />
                {/* Passando os valores para as props de ItemFilme */}
                <ItemFilme
                    titulo="Avengers: Infinity War"
                    imgUrl="https://m.media-amazon.com/images/M/MV5BMjMxNjY2MDU1OV5BMl5BanBnXkFtZTgwNzY1MTUwNTM@._V1_.jpg"
                    ano="2018"
                />
            </Item.Group>
        </Segment>
    )
}

export default ListaFilmes
```