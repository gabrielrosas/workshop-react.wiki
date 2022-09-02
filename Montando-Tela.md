## Baixe o código inicial (opcional)
Se você **NÃO** estiver continuando a etapa anterior, poderá baixar o código inicial desta etapa abaixo. Isso configura o diretório de forma que seja idêntico ao resultado da etapa anterior.

**`git checkout montanto-tela`**

Novamente, isso **NÃO** é necessário se você acabou de terminar a etapa anterior.

## Passos

1. Arquivo: `src/Componentes/CampoBusca.js`
```javascript
import {
    Button,
    Input,
} from 'semantic-ui-react'

function CampoBusca() {
    
    return (
        <Input action fluid placeholder='Busca...'>
            <input />
            <Button content="Pesquisar" icon='search' />
        </Input>
    )
}

export default CampoBusca;
```

2. Arquivo: `src/Componentes/ItemFilme.js`
```javascript
import {
    Button,
    Item,
} from 'semantic-ui-react'

function ItemFilme() {
    return (
        <Item>
            <Item.Image
                size='tiny'
                src= "https://react.semantic-ui.com/images/wireframe/image.png"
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

3. Arquivo: `src/Componentes/ListaFilmes.js`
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
                <ItemFilme/>
            </Item.Group>
        </Segment>
    )
}

export default ListaFilmes
```

4. Arquivo: `src/App.js`
```javascript
import {
  Container,
  Header,
  Divider, //Importar
} from 'semantic-ui-react'

import './App.css';

//Importar novos componentes
import CampoBusca from './Componentes/CampoBusca';
import ListaFilmes from './Componentes/ListaFilmes';

function App() {
  return (
    <Container text className="containerPage">
      <Header as='h1'>Avaliação de Filmes</Header>

      {/* Adicionar campo de busca */}
      <Divider/>
      <CampoBusca/>
      <Divider/>

      {/* Adicionar lista de filmes */}
      <ListaFilmes/>
    </Container>
  );
}

export default App;
```

## Documentação
* [`<Button/>`](https://react.semantic-ui.com/elements/button/)
* [`<Input/>`](https://react.semantic-ui.com/elements/input/)
* [`<Item/>`](https://react.semantic-ui.com/views/item/)
* [`<Segment/>`](https://react.semantic-ui.com/elements/segment/)
* [`<Divider/>`](https://react.semantic-ui.com/elements/divider/)