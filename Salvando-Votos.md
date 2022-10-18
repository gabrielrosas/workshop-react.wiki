## Baixe o código inicial (opcional)
Se você **NÃO** estiver continuando a etapa anterior, poderá baixar o código inicial desta etapa abaixo. Isso configura o diretório de forma que seja idêntico ao resultado da etapa anterior.

`git checkout salvando-votos`

Novamente, isso **NÃO** é necessário se você acabou de terminar a etapa anterior.

## Passos

1. Arquivo `src/App.js`
```javascript
import { useState, useEffect } from 'react' //importando useEffect

import axios from 'axios'

import {
  Container,
  Header,
  Divider
} from 'semantic-ui-react'

import './App.css';

import CampoBusca from './Componentes/CampoBusca';
import ListaFilmes from './Componentes/ListaFilmes';

const parseRecord = (record) => {
  return {
    titulo: record.Title,
    imgUrl: record.Poster,
    ano: record.Year,
    id: record.imdbID,
  }
}

function App() {
  const [loading, setLoading] = useState(false) 
  const [records, setRecords] = useState([])

  //criando estados dos votos
  const [votos, setVotos] = useState(() => {
    try {
      const value = JSON.parse(localStorage.getItem("votos"))
      return value || {}
    } catch (error) {
      
    }
    return {}
  })

  //função para salvar os votos
  const salvarVoto = (id, voto) => {
    setVotos({
      ...votos,
      [id]: voto
    })
  }

  //useEffect para salvar as alterações no localStage
  useEffect(() => {
    try {
        localStorage.setItem("votos", JSON.stringify(votos))
    } catch (error) {
        localStorage.setItem("votos", "{}")
    }
  }, [votos])

  const search = (termo) => {
    if (termo) {
      setLoading(true)
      const urlTermo = encodeURIComponent(termo)
      axios.get(`https://www.omdbapi.com/?s=${urlTermo}&apikey=${process.env.REACT_APP_APIKEY}`).then((result) => {
        try {
          const newRecords = result.data.Search.map(parseRecord)
          setRecords(newRecords)
        } catch (error) {
          setRecords([])
        }
        setLoading(false)
      })
    }
  }

  //passando as novas propriedades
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
        salvarVoto={salvarVoto}
        votos={votos}
      />
    </Container>
  );
}

export default App;
```

2. Arquivo `src/Componentes/ListaFilmes.js`
```javascript
import {
    Item,
    Segment,
    Placeholder,
    Icon,
    Header
} from 'semantic-ui-react'

import ItemFilme from './ItemFilme'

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

function ListaFilmes({ loading, records, salvarVoto, votos }) { //Recebendo novas propriedades

    if (loading) {
        return (
            <Segment loading>
                {renderLoading()}
            </Segment>
        )
    }

    if(records.length > 0) {
        //passando novos para o item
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
                            salvarVoto={salvarVoto}
                            voto={votos[record.id]}
                        />
                    ))}
                </Item.Group>
            </Segment>
        )
    }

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

3. Arquivo `src/Componentes/ItemFilme.js`
```javascript
import { useState } from 'react'

import {
    Button,
    Item,
} from 'semantic-ui-react'

function ItemFilme({ imgUrl, titulo, ano, salvarVoto, id, voto }) { //recebendo novos parametros
    const [over, setOver] = useState(0)

    const onMouseLeave = () => {
        setOver(0)
    }

    const onMouseEnter = (btnVoto) => () => {
        setOver(btnVoto)
    }

    //Alterando para mostrar o resultado
    const getIcon = (btnVoto) => {
        if ((over && over >= btnVoto) || (voto && voto >= btnVoto)) {
            return "star"
        }
        return  "star outline"
    }

    // evento de click nos botões de votação
    const onClick = (btnVoto) => () => {
        salvarVoto(id, btnVoto)
    }

    // passando o onClick para os componentes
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
                        <Button onClick={onClick(1)} onMouseEnter={onMouseEnter(1)} icon={getIcon(1)} />
                        <Button onClick={onClick(2)} onMouseEnter={onMouseEnter(2)} icon={getIcon(2)} />
                        <Button onClick={onClick(3)} onMouseEnter={onMouseEnter(3)} icon={getIcon(3)} />
                        <Button onClick={onClick(4)} onMouseEnter={onMouseEnter(4)} icon={getIcon(4)} />
                        <Button onClick={onClick(5)} onMouseEnter={onMouseEnter(5)} icon={getIcon(5)} />
                    </Button.Group>
                </Item.Extra>
            </Item.Content>
        </Item>
    )
}

export default ItemFilme;
```

## Documentação
* [`LocalStorage.getItem`](https://developer.mozilla.org/pt-BR/docs/Web/API/Storage/getItem)
* [`LocalStorage.setItem`](https://developer.mozilla.org/pt-BR/docs/Web/API/Storage/setItem)
* [`useEffect`](https://reactjs.org/docs/hooks-effect.html)
