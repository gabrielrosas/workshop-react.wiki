## Passos
1. Arquivo `src/Componentes/PrimeiroComponente.js`:
```javascript
function PrimeiroComponente() {
    return (
        <div>Componente</div>
    )
}

export default PrimeiroComponente;
```

2. Arquivo `src/App.js`:
```javascript
import {
  Container,
  Header,
} from 'semantic-ui-react'

import './App.css';

import PrimeiroComponente from './Componentes/PrimeiroComponente' //Adicionar

function App() {
  return (
    <Container text className="containerPage">
      <Header as='h1'>Avaliação de Filmes</Header>

      <PrimeiroComponente/> {/* Adicionar */}
    </Container>
  );
}

export default App;
```

## Documentação
* [`<Container/>`](https://react.semantic-ui.com/elements/container/)
* [`<Header/>`](https://react.semantic-ui.com/elements/header/)