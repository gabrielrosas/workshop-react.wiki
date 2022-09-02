1. Arquivo `src/Components/ItemFilme.js`
```javascript
import {
    Button,
    Item,
} from 'semantic-ui-react'

function ItemFilme() {
    return (
        <Item>
            <Item.Image
                size="tiny"
                src="https://react.semantic-ui.com/images/wireframe/image.png"
            />
            <Item.Content>
                <Item.Header>Titulo</Item.Header>
                <Item.Meta>Ano: 2022</Item.Meta>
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

2. Arquivo `src/Componentes/ListaFilmes.js`:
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
                <ItemFilme/>
                <ItemFilme/>
                <ItemFilme/>
            </Item.Group>
        </Segment>
    )
}

export default ListaFilmes
```

3. Arquivo `src/App.js`
```javascript
import {
  Container,
  Header,
  Divider
} from 'semantic-ui-react'

import './App.css';

import CampoBusca from './Componentes/CampoBusca'
import ListaFilmes from './Componentes/ListaFilmes' //Adicionar

function App() {
  return (
    <Container text className="containerPage">
      <Header as='h1'>Avaliação de Filmes</Header>

      <Divider/>
      <CampoBusca/>
      <Divider/>

      <ListaFilmes/> {/* Adicionar */}
    </Container>
  );
}

export default App;
```


