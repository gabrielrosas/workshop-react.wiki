1. Arquivo `src/Componentes/CampoBusca.js`:
```javascript
function CampoBusca() {
    return (
        <div>Componente</div>
    )
}

export default CampoBusca;
```

2. Arquivo `src/App.js`:
```javascript
import {
  Container,
  Header,
} from 'semantic-ui-react'

import './App.css';

import CampoBusca from './Componentes/CampoBusca' // Importe o novo componente

function App() {
  return (
    <Container text className="containerPage">
      <Header as='h1'>Avaliação de Filmes</Header>

      <CampoBusca/> {/* Renderizando o novo componente */}
    </Container>
  );
}

export default App;
```