Si nos encontramos en una página y queremos que al pinchar en un botón, nos redirija a otra página, haremos lo siguiente:

```jsx
import { useNavigate } from "react-router-dom";
...

const FlechaVolver = () => {

    const navigate = useNavigate()

    return (
        <Button onClick={() => navigate(constants.root + "NombrePagina/" + parametro1 + ...)}>
             ...
        </Button>
    )
}

export default FlechaVolver
```

Si simplemente queremos volver a la página anterior
```jsx
import { useNavigate } from "react-router-dom";
...

const FlechaVolver = () => {

    const navigate = useNavigate()

    return (
        <Button onClick={() => navigate(-1)}>
             ...
        </Button>
    )
}

export default FlechaVolver
```