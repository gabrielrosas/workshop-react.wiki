## Baixe o código inicial (opcional)
Se você **NÃO** estiver continuando a etapa anterior, poderá baixar o código inicial desta etapa abaixo. Isso configura o diretório de forma que seja idêntico ao resultado da etapa anterior.

`git checkout passando-propriedades-2`

Novamente, isso **NÃO** é necessário se você acabou de terminar a etapa anterior.

## Passos

1. Arquivo: `src/Componentes/ListaFilmes.js`
```javascript
import {
    Item,
    Segment,
} from 'semantic-ui-react'

import ItemFilme from './ItemFilme'

function ListaFilmes({ records }) {
    return (
        <Segment>
            <Item.Group divided>
                {records.map((record) => (
                    <ItemFilme
                        key={record.id}
                        imgUrl={record.imgUrl}
                        titulo={record.titulo}
                        ano={record.ano}
                        id={record.id}
                    />
                ))}
            </Item.Group>
        </Segment>
    )
}

export default ListaFilmes
```

2. Arquivo: `src/App.js`
```javascript
import {
  Container,
  Header,
  Divider
} from 'semantic-ui-react'

import './App.css';

import CampoBusca from './Componentes/CampoBusca';
import ListaFilmes from './Componentes/ListaFilmes';

// Criando array com dados dos filmes
const recordsMock = [{
  titulo: "The Avengers",
  imgUrl: "https://m.media-amazon.com/images/M/MV5BNDYxNjQyMjAtNTdiOS00NGYwLWFmNTAtNThmYjU5ZGI2YTI1XkEyXkFqcGdeQXVyMTMxODk2OTU@._V1_.jpg",
  ano: 2012,
  id: "tt0848228",
},{
  titulo: "Avengers: Endgame",
  imgUrl: "https://m.media-amazon.com/images/M/MV5BMTc5MDE2ODcwNV5BMl5BanBnXkFtZTgwMzI2NzQ2NzM@._V1_.jpg",
  ano: 2019,
  id: "tt4154796",
},{
  titulo: "Avengers: Infinity War",
  imgUrl: "https://m.media-amazon.com/images/M/MV5BMjMxNjY2MDU1OV5BMl5BanBnXkFtZTgwNzY1MTUwNTM@._V1_.jpg",
  ano: 2018,
  id: "tt4154756",
}]

function App() {
  return (
    <Container text className="containerPage">
      <Header as='h1'>Avaliação de Filmes</Header>

      <Divider/>
      <CampoBusca/>
      <Divider/>
      {/* Passando os dados dos filmes por props */}
      <ListaFilmes records={recordsMock}/>
    </Container>
  );
}

export default App;
```