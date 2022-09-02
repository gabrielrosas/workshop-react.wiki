## Baixe o código inicial (opcional)
Se você **NÃO** estiver continuando a etapa anterior, poderá baixar o código inicial desta etapa abaixo. Isso configura o diretório de forma que seja idêntico ao resultado da etapa anterior.

### `git checkout montanto-tela`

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