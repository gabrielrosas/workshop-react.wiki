1. Arquivo `src/Componentes/CampoBusca.js`:
```javascript
import {
    Button,
    Input,
} from 'semantic-ui-react' //Adicionar

function CampoBusca() {
    // Alterar retorno do componente
    return (
        <Input action fluid placeholder='Busca...'>
            <input />
            <Button content="Pesquisar" icon='search' />
        </Input> 
    )
}

export default CampoBusca;
```
(Documentação: https://react.semantic-ui.com/elements/input/#variations-action-labeled-button)


2. Arquivo `src/App.js`:
```javascript
import {
  Container,
  Header,
  Divider //Adicionar
} from 'semantic-ui-react'

import './App.css';

import CampoBusca from './Componentes/CampoBusca'

function App() {
  return (
    <Container text className="containerPage">
      <Header as='h1'>Avaliação de Filmes</Header>

      <Divider/> {/* Adicionar */}
      <CampoBusca/>
      <Divider/> {/* Adicionar */}
    </Container>
  );
}

export default App;

```