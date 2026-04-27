# Aeroplano - Ejercicio TypeScript

## Descripcion
Proyecto de modelado de un aeroplano usando clases en TypeScript.

## Consignas

### 1) Identificar las relaciones de jerarquia
En el codigo no hay jerarquia de herencia (`extends`), por lo tanto no existe relacion de clase padre/hija.
La relacion principal es de composicion: `Aeroplano` esta compuesto por `Helice`, `Alas`, `TrendeAterrizaje` y `Cubierta`.
La clase `Turbina` esta definida, pero no se integra en `Aeroplano` en esta version.

### 2) Diferencia en tiempo de ejecucion entre Composicion y Agregacion
La diferencia principal no suele ser de velocidad, sino de ciclo de vida y propiedad de objetos.

- Composicion: el contenedor posee y controla sus partes.
- Agregacion: el contenedor referencia objetos externos que pueden existir independientemente.

En resumen, la diferencia esta en la gestion de vida util y el acoplamiento, no en una mejora de rendimiento fija.
