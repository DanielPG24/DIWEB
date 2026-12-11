Explicación breve de los errores corregidos
1. Error en las variables CSS: La cabecera no aplicaba correctamente el espaciado porque se utilizó var(espaciado) en lugar de var(--espaciado). Se corrigió la sintaxis.

2. Error en las tarjetas: Las tarjetas no cabían correctamente en una misma fila porque content-box no incluía el padding ni los bordes en el ancho. Se cambió a border-box y se ajustó la distribución con Flexbox.

3. Error en el color de los precios: Los precios aparecían verdes porque había una segunda regla .precio que sobrescribía el color naranja. Se eliminó esa regla para mantener el color definido en la variable CSS.

4. Error en el formulario: Los campos podían sobrepasar el ancho de su contenedor debido al padding. Con box-sizing: border-box se corrigió el problema.

5. Error de adaptación a móviles: Las tarjetas no se reorganizaban en pantallas pequeñas. Se añadió una regla @media para colocarlas una debajo de otra.