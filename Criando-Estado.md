## Baixe o código inicial (opcional)
Se você **NÃO** estiver continuando a etapa anterior, poderá baixar o código inicial desta etapa abaixo. Isso configura o diretório de forma que seja idêntico ao resultado da etapa anterior.

`git checkout criando-estado`

Novamente, isso **NÃO** é necessário se você acabou de terminar a etapa anterior.

## Passos

1. Arquivo `src/App.js`
```javascript
import { useState } from 'react' //importando  useState

import {
  Container,
  Header,
  Divider
} from 'semantic-ui-react'

import './App.css';

import CampoBusca from './Componentes/CampoBusca';
import ListaFilmes from './Componentes/ListaFilmes';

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
  //Criando estados
  const [loading, setLoading] = useState(false) 
  const [records, setRecords] = useState([])

  //ccriando função base para a busca
  const search = (termo) => {
    if (termo) {
      console.log({ termo })
      setLoading(true)

      setTimeout(() => {
        setLoading(false)
        setRecords(recordsMock)
      }, 2000)
    }
  }

  //Passando propriedades para os camponentes
  return (
    <Container text className="containerPage">
      <Header as='h1'>Avaliação de Filmes</Header>

      <Divider/>
      <CampoBusca
        loading={loading} 
        search={search}
      />
      <Divider/>

      <ListaFilmes 
        loading={loading}
        records={records}
      />
    </Container>
  );
}

export default App;
```

2. Arquivo: `src/Componentes/CampoBusca.js`
```javascript
import { useState } from 'react' //importando useState

import {
    Button,
    Input,
} from 'semantic-ui-react'

function CampoBusca({ loading, search }) { //Recebendo novas propriedades
    const [termo, setTermo] = useState('') //Criando estado para o campo de busca

    //Função para chamar a busca
    const submit = () => {
        search(termo)
    }

    //Função de evento onChange do campo de busca
    const onChange = (event) => {
        setTermo(event.target.value)
    }

    //Passando as propriedades para os campanentes da tela
    return (
        <Input action fluid onChange={onChange} value={termo} placeholder='Busca...' disabled={loading}>
            <input />
            <Button content="Pesquisar" icon='search' loading={loading} onClick={submit}/>
        </Input>
    )
}

export default CampoBusca;
```

3. Arquivo `src/Componentes/ListaFilmes.js`
```javascript
// importando novos componentes
import {
    Item,
    Segment,
    Placeholder,
    Icon,
    Header
} from 'semantic-ui-react'

import ItemFilme from './ItemFilme'

//Criando função para rodar loading
function renderLoading() {
    return [... new Array(5)].map((value, index) => (
        <Placeholder key={`p_${index}`}>
            <Placeholder.Header image>
                <Placeholder.Line />
                <Placeholder.Line />
                <Placeholder.Line />
            </Placeholder.Header>
        </Placeholder>
    ))
}

function ListaFilmes({ loading, records }) { //Recebendo novas propriedades

    //Rederizando loading
    if (loading) {
        return (
            <Segment loading>
                {renderLoading()}
            </Segment>
        )
    }

    // validação de quantidade de registros
    if(records.length > 0) {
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

    // retorno de mensagem
    return (
        <Segment placeholder>
          <Header icon>
            <Icon name='video' />
            Nenhum registro encontrado
          </Header>
        </Segment>
    )
}

export default ListaFilmes
```

4. Arquivo `src/Componentes/ItemFilme.js`
```javascript
import { useState } from 'react' //Importando useState

import {
    Button,
    Item,
} from 'semantic-ui-react'

function ItemFilme({ imgUrl, titulo, ano }) {
    const [over, setOver] = useState(0) //criando estado para hover

    //função para onMouseLeave
    const onMouseLeave = () => {
        setOver(0)
    }

    //função para onMouseEnter
    const onMouseEnter = (btnVoto) => () => {
        setOver(btnVoto)
    }

    //função para retornar icone correto
    const getIcon = (btnVoto) => {
        if ((over && over >= btnVoto)) {
            return "star"
        }
        return  "star outline"
    }

    // passando as propriedades dos componentes
    return (
        <Item>
            <Item.Image
                size='tiny'
                src= {imgUrl} 
            />
            <Item.Content>
                <Item.Header>{titulo}</Item.Header>
                <Item.Meta>Ano: {ano}</Item.Meta>
                <Item.Extra>
                    <Button.Group onMouseLeave={onMouseLeave}>
                        <Button onMouseEnter={onMouseEnter(1)} icon={getIcon(1)} />
                        <Button onMouseEnter={onMouseEnter(2)} icon={getIcon(2)} />
                        <Button onMouseEnter={onMouseEnter(3)} icon={getIcon(3)} />
                        <Button onMouseEnter={onMouseEnter(4)} icon={getIcon(4)} />
                        <Button onMouseEnter={onMouseEnter(5)} icon={getIcon(5)} />
                    </Button.Group>
                </Item.Extra>
            </Item.Content>
        </Item>
    )
}

export default ItemFilme;
```

## Documentação
* [`<Placeholder/>`](https://react.semantic-ui.com/elements/placeholder/)
* [`<Icon/>`](https://react.semantic-ui.com/elements/icon/)
* [`<Header/>`](https://react.semantic-ui.com/elements/header/)
* [`useState`](https://reactjs.org/docs/hooks-state.html)