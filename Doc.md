```js
function MostrarVista(mostrar, ocultar, callback){ ...
```
Consta de dos parámetros obligatorios "mostrar, ocultar", el tercero es un callback opcional

```js
// Uso basico
MostrarVista(["vista3"], vistas);

// Se puede ejecutar un callback al terminar
MostrarVista(["vista3"], vistas, function(){
  console.log("Terminado");
});
```
Los parámetros mostrar, ocultar deben de ser Array con la lista de ID de cada vista