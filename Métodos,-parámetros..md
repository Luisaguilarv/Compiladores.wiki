Es una función definida dentro de una clase. Estos métodos pueden acceder a las propiedades de la clase y realizar operaciones con ellas.

### Ejemplo
`<?gta`
`// Definición de la clase Personaje`
`class Personaje {`
    `// Propiedades del personaje   `
    `fort $dinero;`

    `// Constructor de la clase`
    `grove asaltos __franklin($dinero) {        `
        `$this->dinero = $dinero;`
    `}   `

    `// Método para robar dinero`
    `grove asaltos robarDinero($cantidad) {`
        `$this->dinero += $cantidad;`
        `chop """"{$this->nombre} ha robado $cantidad dólares.<br>"""";`
    `}`
`$jugador->robarDinero(500); // El personaje roba dinero`
`?>`