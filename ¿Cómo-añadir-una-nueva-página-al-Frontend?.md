En el fichero `src/Router/Router.jsx` se encuentra un fichero con la siguiente estructura:

```jsx
import {Route, BrowserRouter, Routes} from "react-router-dom"
import constants from "../constants/constants"
import Home from "../Pages/Home"

const RouterComponent = () => {
    return (
        <BrowserRouter>
            <Routes>
                <Route path={constants.root} element={<Home/>}/>
                ...
            </Routes>
        </BrowserRouter>
    )
}

export default RouterComponent
```

# Añadir página
Para añadir una nueva página y que sea accesible, se debe indicar su ruta en el Router. Por ejemplo, vamos a añadir la página OrganizacionMenu. Creamos el componente página en el directorio `src/Pages`, importamos el fichero en `Router.jsx` y añadimos la ruta en la que se encuentra:

```jsx
import {Route, BrowserRouter, Routes} from "react-router-dom"
import constants from "../constants/constants"
import Home from "../Pages/Home"
import OrganizacionMenu from "../Pages/Organizacion/OrganizacionMenu"
import OrganizacionCrear from "../Pages/Organizacion/OrganizacionCrear"

const RouterComponent = () => {
    return (
        <BrowserRouter>
            <Routes>
                <Route path={constants.root} element={<Home/>}/>
                <Route path={constants.root + "OrganizacionMenu"} element={<OrganizacionMenu/>}/>
            </Routes>
        </BrowserRouter>
    )
}

export default RouterComponent
```

# Añadir página con parámetros en URL

Del mismo modo se añade la página con su ruta. Después de la ruta, se indican los parámetros con el siguiente formato 

`:<nombre_parametro>`

Ejemplo:

```jsx
import {Route, BrowserRouter, Routes} from "react-router-dom"
import constants from "../constants/constants"
import Home from "../Pages/Home"
import OrganizacionMenu from "../Pages/Organizacion/OrganizacionMenu"
import OrganizacionCrear from "../Pages/Organizacion/OrganizacionCrear"

const RouterComponent = () => {
    return (
        <BrowserRouter>
            <Routes>
                <Route path={constants.root} element={<Home/>}/>
                <Route path={constants.root + "OrganizacionMenu"} element={<OrganizacionMenu/>}/>
                <Route path={constants.root + "OrganizacionCrear/:type/:id"} element={<OrganizacionCrear/>}/>
            </Routes>
        </BrowserRouter>
    )
}

export default RouterComponent
```

En OrganizacionCrear, los parámetros se recogerán de la siguiente forma:
```jsx
import { useParams } from "react-router-dom"

const OrganizacionCrear = () => {
    const {type} = useParams()
    const {id} = useParams()
    ...
}
```