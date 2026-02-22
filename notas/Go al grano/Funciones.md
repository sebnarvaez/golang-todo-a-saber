# Contenido

Un vistazo rápido de lo que encontrarás aquí:

- [Definición de una función](#funcs-definicion)
- [Llamar una función](#funcs-llamar)
- [Reglas para nombrar una función](#funcs-nombrar)
  - [Exportadas vs no exportadas](#)
- [Funciones con parámetros](#funcs-parametros)
  - [Parámetros nombrados](#)
- [Restricciones con el espaciado](#funcs-espaciado)
- [Valores de retorno](#)
  - [Múltiples](#)
  - [Nombrados](#)
- [Funciones variádicas](#)
- [Funciones de primera clase](#)
- [Closures](#)
- [Funciones especiales](#)
  - [main()](#)
  - [init()](#)

---

# Referencias

- https://www.cosmiclearn.com/lang-es/go-functions.php - Hasta donde puedo ver, cubre todo lo necesario sobre funciones (y un poco más, que tiene que ver con métodos)
- https://www.alldevstack.com/es/golang-coding-conventions/naming-conventions.html - Dominando las convenciones de nombres. Pepito pa' otro video.
- https://dev.to/valeria_muhembele_b276d49/the-complete-guide-to-go-naming-from-conventions-to-the-art-of-good-names-2efg - Una guía completa para el nombramiento en Go.

---

Bienvenidus! Esta es la serie donde explico conceptos de Go de forma rápida y concisa. Asumo que ya tienes conocimientos básicos de programación, y me concentro en las especificidades del lenguaje. Así que ¡vamos al grano!

Aquí tenemos un archivo de Go muy sencillo, simplemente hemos declarado que estamos en el paquete `main`, y tenemos la forma más básica de una función en Go: Está la palabra clave `func`, que le dice a Go que vamos a declarar una función, seguida del nombre como tal de la función. Luego vienen los clásicos paréntesis, que SIEMPRE tienen que ir, así no tengamos parámetros; y finalmente las llaves que encierran el cuerpo de la función. Esta función `main` de hecho es especial en Go, ya que es el punto de partida de todo programa, y por lo tanto siempre debe de haber exactamente una función `main` en un programa, ni más ni menos. <a name="funcs-definicion"></a>

```go
package main

// Los programas en Go siempre empiezan por la
// función main() del paquete main
func main() {
	// Cuerpo de la función
}
```

> [!info] Reglas para nombrar una función
> El nombre de una función en Golang debe de seguir las siguientes reglas:
> https://www.w3schools.com/go/go_variable_naming_rules.php

<a name="funcs-nombrar"></a>

Para llamar una función, basta con poner su nombre, seguido de los paréntesis, y dentro de los paréntesis, los parámetros que queramos pasarle. En este caso vamos a llamar la función `Println` del paquete `fmt`, la cual imprimirá lo que esté dentro de los paréntesis. Es decir, los _parámetros_ de la función: <a name="funcs-llamar"></a>

```go
package main

import "fmt"

func main() {
	fmt.Println("Hola holaaaa! :3")
}
```

Ejecutamos con `go run .`, y este es el resultado:

```
Hola holaaaa! :3
```

Podemos _crear_ funciones que acepten parámetros, y basta con listarlos dentro de los paréntesis al crear la función. Cada parámetro debe de tener un nombre y su tipo de dato. Ten en cuenta que el orden es nombre y luego tipo. Esto puede ser confuso si vienes de lenguajes como Java o C, que es al revés. <a name="funcs-parametros"></a>

En este ejemplo aceptamos como parámetros una fecha de tipo `time.Time`, y un `bool` que nos indicará si queremos imprimir el mes en letras o no

```go
package main
import "fmt"
import "time"

func ImprimirFecha(fecha time.Time, mesEnLetras bool) {
    var mensaje string

    if mesEnLetras {
        mensaje = "%d de %s de %d"
    } else {
        mensaje = "%d del mes %d de %d"
    }

	fmt.Printf(mensaje,
		fecha.Day(),
		fecha.Month(),
	    fecha.Year())
}


func main() {
  ImprimirFecha(time.Now(), false)
  fmt.Println()
  ImprimirFecha(time.Now(), true)
}
```

Y al ejecutarlo...

```
31 del mes 10 de 2025
31 de October de 2025
```

El mes siempre va a salir en inglés porque Go no lo traduce automáticamente.

### Sobre los saltos de línea

Go tiene unas restricciones... raras en cuanto a los saltos de linea. Por ejemplo, no podemos iniciar una nueva línea justo después de abrir los paréntesis al llamar una función, ni justo antes de cerrarlos. Únicamente nos permite hacerlo después de una coma, entre cada parámetro:

```go
fmt.Printf( // NOPE
	"Hoy es %d de %s de %d.", // Puede haber salto de linea
	tActual.Day(), // Puede haber salto de linea
	tActual.Month(), // Puede haber salto de linea
	tActual.Year() // NOPE
)
```

Lo mismo pasa en otras partes como los condicionales, donde no puedes poner el `else` en una nueva línea, sino que tiene que estar pegado a la llave de cierre del `if`:

```go
if mesEnLetras {
   mensaje = "%d de %s de %d"
} // Go: NOOO POR QUÉ HACES ESTOOOOO!??
else {
   mensaje = "%d del mes %d de %d"
}
```

> [!NOTE]
> Esta es una de esas decisiones sobre el lenguaje que mantiene los tiempos de compilación rápidos, ya que tiene que hacer menos chequeos, pero puede resultar confuso si vienes de otros lenguajes de programación.

## TO-DO

- Valores de retorno
  - Múltiples
  - Nombrados
-
