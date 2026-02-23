---
tags:
  - "#apuntes"
  - devel/lang
  - golang
Creado: 2025-07-22
Actualizado: 2025-10-22
---

## Módulos y dependencias

Para manejar las **dependencias** de un proyecto, se usa `Go Modules` por defecto desde la versión `1.13`, garantizando que se utilicen **versiones específicas** de bibliotecas externas. Para esto hay dos archivos clave:

* **go.mod:** Define el módulo, su versión y las dependencias requeridas, junto con sus respectivas versiones.
* **go.sum:** Asegura la integridad de las dependencias especificadas en `go.mod` al almacenar sumas de verificación (`checksums`) para cada dependencia.

Para inicializar un proyecto, ejecuta el siguiente comando, donde el argumento luego de `init` es la ruta completa del repositorio del proyecto, usualmente github, gitlab o bitbucket:

``` 
go mod init github.com/mi_proyecto
```

Para agregar una dependencia, basta con hacer los `import` correspondientes en los archivos fuente, y luego ejecutar

```
go mod tidy
```

El cual descarga la dependencia y actualiza el archivo `go.mod` con la versión específica del paquete. El mismo comando también sirve para **eliminar** las dependencias que alguna vez se descargaron pero ya no se usan.

Para **actualizar** una dependencia, basta con ejecutar

```
go get -u github.com/fatih/color
```

Que también actualiza `go.mod` y `go.sum`.

## Generalidades

* Los archivos fuente tienen extensión `.go`.
* **Todas las librerías importadas y variables declaradas deben usarse**, o saldrá error de compilación.
* Todos los archivos pertenecen a un *paquete*. Una aplicación puede tener 1 o más paquetes para organizar el código.
* Las aplicaciones siempre inician por el paquete `main`, así que el archivo que tiene la función `main` siempre pertenece a dicho paquete

```go
package main
// Importar librerias
import (
	"fmt"
	"math/rand"
)

func main() {
	// Las funciones y variables exportadas (públicas), empiezan
	// con mayúscula, las no exportadas (privadas) en minúscula.
	// Por eso las funciones de otros paquetes siempre empiezan en mayús.
	fmt.Println("My favorite number is", rand.Intn(10))
}
```

## Variables

Go es estrictamente tipado, pero existen varias formas de definir variables.
```go
// con var, sin inicializar
var esHumano, esAmarillo bool
// con var, inicializadas
var x, y int = 2, 4
// var multilinea
var (
	a = 3
	b = 5
)
// con var, inicializadas e inferencia de tipo
var q1, q2, java = true, false, "no!" // q1 y 12 son bool, java es string
// abreviado con inferencia de tipo
distancia := 123.45 // float
// constante (pueden tener valores character, string, boolean, o números)
const Pi = 3.14

// Se asigna el primer valor devuelto a b, se ignora el segundo.
b, _ := funcion()
```

## Funciones

```go
func swap(x, y string) (string, string) {
	return y, x
}
// Si los valores de retorno tienen nombre, son tratados
// como variables declaradas al principio de la función:

func split(sum int) (x, y int) {
	x = sum * 4 / 9 // No es necesario declarar x,y en el cuerpo
	y = sum - x
	return // El return va vacio porque ya se sabe qué variables retorna.
}
```

### Spread Operator & Variadic Functions

Las funciones pueden aceptar un número indefinido de parámetros. Se usa cuando no sabemos de antemano cuántos datos necesitaremos pasar, y es una buena alternativa a usar un `Slice` como parámetro. Para usar esta funcionalidad, se pone el operador *spread* `...` entre el nombre del último parámetro y su tipo. 


> [!warning] Ten en cuenta
> * El parámetro variable **siempre es el último**.
> * El parámetro variable siempre recibe datos del **mismo tipo**.


```go
// sumIgnoring acepta un int que ignora, y 0 o más ints para sumar
func sum(ignore int, arr... int) int {
	sum := 0
	for i := 0; i < len(arr); i++ {
		if arr[i] != ignore {
			sum += arr[i]
		}
	}
	return sum
}

func main() {
	fmt.Println(sum(1, 1, 2, 1, 4)) // Ignora el 1, retorna  6
	// Tambien pueden usarse slices para el último parámetro,
	// usando el operador spread para "descomprimir" el slice.
	nums := []int{2, 2, 4, 5, 3}
	fmt.Println(sum(2, nums...)) // Ignora el 3, retorna 12
}
```

## Ciclos

```go
// for clásico
for i := 0; i < 10; i++ {
	sum += i
}

// Omitiendo partes
sum := 1
	for sum < 1000 {
		sum += sum
	}
	fmt.Println(sum)
}

// Loop infinito (similar a un while)
for {
	fmt.Println("ho!")
}

// Range, para Slices y Maps
var pow = []int{1, 2, 4, 8, 16, 32, 64, 128}

for i, elem := range pow {
	fmt.Printf("2**%d = %d\n", i, elem)
}
```
## Condicionales

```go
// Normie
if a == 0 {
	//...
}

// Con asignación en la misma expresión
func pow(x, n, lim float64) float64 {
	// v sólo puede usarse en la cláusula if y else
	if v := math.Pow(x, n); v < lim {
		return v
	} else {
		fmt.Printf("%g >= %g\n", v, lim)
	}
	return lim
}

// Switch. La asignación a la variable es opcional.
switch os := runtime.GOOS; os {
	case "darwin": // Funciona con cualquier tipo de dato, no sólo ints.
		fmt.Println("macOS.") // Evalúa sólo la primera condición verdadera. No es necesario el break
	case "linux":
		fmt.Println("Linux.")
	default:
		// freebsd, openbsd,
		// plan9, windows...
		fmt.Printf("%s.\n", os)
}

// Switch sin una condición = switch true
t := time.Now()
switch {
	case t.Hour() < 12:
		fmt.Println("Good morning!")
	case t.Hour() < 17:
		fmt.Println("Good afternoon.")
	default:
		fmt.Println("Good evening.")
}
```

### The Compare pkg


## Defer

Deja la ejecución de un comando para el final de una función. Útil para dejar lista una tarea que **debe ejecutarse**, como cerrar un archivo o una conexión.
```go
func main() {
	defer fmt.Println("world")

	fmt.Println("hello") //imprime primero hello, luego world
}

// Las llamadas continuas a defer se ponen en un stack, y se ejecutan
// en un órden desde la última hacia la primera:

fmt.Println("counting") // Se imprime de primero
// Se imprime de último, primero el 9 y va hacia atrás hasta el 0
for i := 0; i < 10; i++ {
	defer fmt.Println(i)
}

fmt.Println("done") // Se imprime de segundo
```

## Punteros

```go
i, j := 42, 2701

p := &i         // point to i
fmt.Println(*p) // read i through the pointer
*p = 21         // set i through the pointer
fmt.Println(i)  // see the new value of i

p = &j         // point to j
*p = *p / 37   // divide j through the pointer
fmt.Println(j) // see the new value of j

```

## Arrays & Slices

Los arrays tienen una longitud fija en Go.

```go
var a [2]string // Un Array de Strings con longitud 2
a[0] = "Hello"
a[1] = "World"
// a[2] daría un error en tiempo de compilación
```

Un Slice muestra dinámicamente una parte de un array. Es una referencia al array y no guarda datos por sí mismo. Por lo tanto, los cambios hechos en él se reflejan en el array original

```go
primos := [6]int{2, 3, 5, 7, 11, 13}

// Muestra desde el 1er (incluído)
// hasta el 4to (sin incluír) elemento de primos
var s []int = primos[1:4] // [3, 5, 7]
s[0] = 17 // Modifica primos: [2, 17, 5, 7, 11, 13]}

s = primos[:2] // El corte inicial por defecto es 0
s = primos[3:] // El corte final por defecto es la longitud del Array
s = primos[:] // Un Slice del Array completo
```

Se puede declarar directamente un Slice al no especificar la longitud del array. Esto creará un Array con la longitud que se inicialice y asignará automáticamente una referencia a la variable Slice. 

```go
s := []struct {
		i int
		b bool
	}{
		{2, true},
		{3, false},
		{5, true},
	}
fmt.Println(s)
```

### Longitud y Capacidad

La **longitud** `len()` de un Slice es la cantidad de elementos que posee, mientras que su **capacidad** `cap()` es la cantidad de elementos en el Array al que referencia *contados a partir del corte inicial*. Siempre que se pueda, las operaciones de *re-slicing* simplemente cambiarán la referencia al punto inicial y final del Array, **siempre que su capacidad lo permita.**

```go
func printSlice(s []int) {
	fmt.Printf("len=%d cap=%d %v\n", len(s), cap(s), s)
}

func main() {
	s := []int{1, 2, 3, 4, 5, 6} 
	printSlice(s) // len=6 cap=6 [1, 2, 3, 4, 5, 6]

	// Re-slicing
	s := a[:1] // Disminuye la longitud
	printSlice(s) // len=1 cap=6 [1]

	s = s[:4] // Extiende la longitud 
	printSlice(s) // len=4 cap=6 [1, 2, 3, 4]

	s = s[2:4] // Disminuye la capacidad 
	printSlice(s) // len=4 cap=6 [1, 2, 3, 4]

	s = s[:8] // Supera la capcidad, error en tiempo de ejecución
	printSlice(s)
}
```

### Tamaño dinámico

Otra forma de crear Slices es con `make(),` que permite asignar una capacidad grande de antemano, aún sin conocer los elementos.

```go
s := make([]int, 0, 5) // [], Un Slice sin elementos pero de capacidad 5.
```

Para añadir elementos a un Slice, se usa el método `append()`. Cuando el array llega a su limite, *se crea uno nuevo*, copiando todos sus elementos, añadiendo el nuevo elemento y asignando la nueva referencia al Slice. La capacidad del nuevo Array **se duplica**. Esto puede ser una operación computacional **costosa**, por lo que siempre que pueda es mejor asignar una capacidad adecuada desde el principio.

```go
s = append(s, 1) // [1], su capacidad sigue siendo 5
s = append(s, 2, 3, 4, 5) // [1, 2, 3, 4, 5]
s = append(s, 6) // Capacidad superada, se crea un nuevo Array de longitud 10 (duplicada), con todos los elementos del anterior más el nuevo 6.
```

## Mapas

```go
var edades map[string]int

func main() {
	// Crea un mapa con llaves tipo String y valores
	// tipo int
	edades = make(map[string]int)
	edades["Sebastian"] = 30
	fmt.Println(edades["Sebastian"])
}

```

## Types

### Type Definition

Se pueden definir nuevos tipos de dato con la instrucción `type`, a partir de otro tipo base. El nuevo tipo tendrá todos los atributos del tipo base, *más no sus métodos*. Como es un tipo nuevo, el compilador lanzará un error si intentamos pasarlo cuando se espera su tipo base, u otro tipo con la misma base:

```go
// Crea un nuevo tipo con map[string]int
// como tipo de base (underlying type)
type InfoEdades map[string]int 

// Se puede usar en argumentos:
func edadSebas(edades InfoEdades) {
	fmt.Println(edades["Sebastian"])
}

// Se pueden implementar metodos sobre el nuevo tipo:
func (info InfoEdades) Nacimiento(nombre string) int {
	ahora := time.Now()
	return ahora.Year() - info[nombre]
}

func main() {
	edades = make(InfoEdades)
	edades["Sebastian"] = 30
	edadSebas(edades)
	
	fmt.Printf("Sebas nació en %d\n", edades.Nacimiento("Sebastian"))
}
```

> [!warning] Recuerda
> * Un tipo nuevo **no puede acceder** a los métodos de su tipo base. 
> * Un tipo nuevo **no puede usarse intercambiablemente** con su tipo base, **ni con otros tipos derivados** del mismo tipo base.

Se pueden aceptar tipos de dato que tengan de base a `T` con el operador tilde `~`:

```go
// Acepta cualquier tipo definido con string como base
func ImprimeString (str ~string)
```
### Alias

También se pueden crear `alias`, los cuales simplemente actúan como un sinónimo del tipo de dato, por lo que podrá acceder tanto a sus atributos como a sus métodos:
```go
// La diferencia entre un alias y un nuevo tipo es el igual (=)
type InfoEdades = map[string]int 
```

Algunos de sus casos de uso son **incrementar la legibilidad** y para procesos de **refactorización**; Por ej. si se necesita cambiar el nombre de un tipo pero ya se tiene una gran cantidad de código que lo utiliza, se puede usar un alias y que tanto el nombre nuevo como el viejo sigan funcionando mientras se completa la migración.

> [!warning] A tener en cuenta
> * Un alias **no puede implementar nuevos métodos**, ya que es simplemente un apodo a otro tipo.

### Conversion

Se puede convertir un tipo a otro usando `T(v)`. 

```go
// con var, sin inicializar
var x int = int(4.5) // Se conserva únicamente la parte entera.
```

> [!warning] Ten en cuenta
> * Go no soporta conversión implícita.
> * Una conversión **siempre copia** el valor, lo cual puede tener repercusiones de desempeño.

### Assertions



### Generics
*v1.18*
Proveen una forma de aceptar valores *genéricos*, para evitar tener que escribir la misma funcionalidad para diferentes tipos de dato.
```go
// Función suma puede aceptar un int o un float.
// Definimos un Generic llamado T que puede ser cualquiera de los dos
func Add[T int | float64](a T, b T) T {
	return a + b
}

// Sin embargo, hay muchos tipos de int y floats (int8,int32...)
// Podemos definir un nuevo tipo que contiene todos los posibles tipos
// y usarlo como Generic
type Num interface {
	int8 | int16 | int32 | float32 | float64
}

func Add[T Num](a T, b T) T {
	return a + b
}
```
#### Constraints pkg.

El paquete golang.org/x/exp/constraints ofrece los siguientes tipos de dato que agrupa varios de los tipos base de Go. Basta con importarlo y usar sus tipos:

* [Complex](https://pkg.go.dev/golang.org/x/exp/constraints#Complex)
- [Float](https://pkg.go.dev/golang.org/x/exp/constraints#Float)
- [Integer](https://pkg.go.dev/golang.org/x/exp/constraints#Integer)
- [Ordered](https://pkg.go.dev/golang.org/x/exp/constraints#Ordered) *(Osbsoleto, el paquete cmp ya trae este tipo).* Signed, Unsigned y strings
- [Signed](https://pkg.go.dev/golang.org/x/exp/constraints#Signed)
- [Unsigned](https://pkg.go.dev/golang.org/x/exp/constraints#Unsigned)

```go
import "golang.org/x/exp/constraints"

func Add[T constraints.Signed | constraints.Unsigned ](a T, b T) T {
	return a + b
}
```

#### interface{} & any

Escribir `interface{}` como tipo significa aceptar efectivamente **cualquier** tipo, ya que todos los tipos son una interfaz con cero o más métodos. Esto permite escribir código con una flexibilidad similar a la de un tipado dinámico (*aunque con desventajas similares*, por lo que ha de usarse con cuidado). `any`*(v1.18)* es un alias de `interface{}`, y está ahí sólo para hacer los programas más legibles.


```go
// La función Unmarshal del paquete encoding/json decodifica data
// y guarda el resultado en el valor al que apunta v
func Unmarshal(data []byte, v any) error
```

## Structs

Go **No** es un lenguaje orientado a objetos, pero sus `struct` son similares. Permiten representar datos de forma estructurada (con características y comportamientos). Una estructura es en realidad un nuevo tipo de dato, que puede contener propiedades y métodos. Las propiedades se definen en la declaración, dentro de los `{}`, mientras que los métodos se definen por fuera, en cualquier lugar **dentro del paquete**, usando la sintaxis `func (TipoReceptor receptor) Metodo(arg string) {...}`:

```go
type Vertex struct {
	X int
	Y int
}

// Crea instancias de Vertex
v1 := Vertex(1, 2)
v2 := Vertex(Y: 3) // X se declara implicitamente como 0.

// Método de Vertex (Público porque empieza en mayús.):
func (v Vertex) VertexDif(v2 Vertex) Vertex {
	return Vertex(v2.X - v.X, v2.Y - v.Y)
}

// También pueden declararse tipos customizados, y añadirles métodos:
type MiFloat float64 

func (f MyFloat) Abs() float64 {
	if f < 0 {
		return float64(-f)
	}
	return float64(f)
}

// Si se necesita modificar el receptor, se usan punteros
func (v *Vertex) Scale(f float64) {
	// No es necesario escrbir (*v).X a pesar de que v es un puntero.
	v.X = v.X * f 
	v.Y = v.Y * f
	// No retorna nada porque el Vertex original fue modificado.
}
```

#### Empty Sctructs

La estructura vacía es el tipo de dato más eficiente en cuanto a la memoria, consumiendo **0kbs**.

```go
var s struct{} // No ocupa espacio en memoria
```

Tienen diferentes usos, como implementar un *Set*, es decir, algo parecido a una lista, pero cuyos elementos no pueden repetirse:

```go
// Los valores del mapa no consumen memoria, por lo que
// básicamente sólo guardamos las llaves
miSet := make(map[string]struct{})
```

Notificación de que ocurrió un evento, sin necesidad de pasar data, usando `channels`:

```go
// Los primeros brackets {} son para definir el tipo de dato (empty struct)
// Los segundos para inicializarla
done <- struct{}{}
```

Agrupar varios métodos relacionados en un tipo que no necesita de un *estado*:

```go
type MiApi struct{}

func (api MyApi) ContarUsuarios() int {
	// Implementacion...
}
```

#### Tags & Reflection

Guardan *metadatos* de los campos de una estructura, que luego el programa puede leer en *tiempo de ejecución* y comportarse de formas diferentes, incluso sin saber qué viene ahí de antemano. Se escriben justo al frente de un campo, con la sintaxis `<tag>:"valor1,valor2,..."`. El caso más famoso es para usar con el paquete `encoding/json`:

```go
type User struct {
	Name sting `json:"name"` // Renombra el campo a name (en minuscula)
	internalSecret string `json:"-"`// No se codifica en el json
	// Se guarda como is_published SOLAMENTE si el valor no es nulo
	// (En caso de los booleanos, si no es false)
	Published bool `json:"is_published,omitempty"`
}
```

En este caso, las tags nos dan control completo sobre los campos en el JSON, sin modificar la estructura como tal. Las tags funcionan gracias a un mecanismo llamado **reflection**, implementado en el paquete `reflect`. El funcionamiento es más o menos el siguiente:

![[Pasted image 20251014135903.png]]
### Composition

Es el "equivalente" a la herencia en Go, aunque no es lo mismo. Si en la definición de una estructura aparece un tipo de dato sin nombre, se podrá acceder a las propiedades y métodos de ese tipo directamente desde el tipo "padre":

```go
type Contact struct {
	email sring
	tel string
}

type Enterprise struct {
	name string
	tel  string
}

type Person struct {
	name string
	age  int

	Contact // Un type, sin nombre asignado
	Enterprise
}

func main() {
	person := Person{
		name: "Sebastian",
		age:  30,
		// Se asigna una estructura de este mismo tipo
		Contact: Contact{
			email: "sebasnr95@gmail.com",
			tel: "3103969450,
		},
		
		Enterprise: Enterprise{
			name: "TSI",
			tel:  "3123512315",
		},
	}
	// Se puede acceder directamente a la propiedad de Contact desde Person
	fmt.Println(person.email)
	// Si hay un conflicto de nombres entre una de las propiedades de
	// la estructura embebida y la estructura raíz, se usa la propiedad
	// de la estructura raiz
	fmt.Println(person.name)
	// Si hay conflictos entre las propiedades de dos estructuras embebidas,
	// se pueden resolver especificando el tipo
	fmt.Println(person.Enterprise.tel)
	fmt.Println(person.Contact.tel)

```

## Interfaces

Una interfaz simplemente define un conjunto de métodos a implementar. Un tipo implementa una interfaz *implícitamente*. Es decir, basta con implementar sus métodos, no es necesario declarar nada.
En realidad, una variable declarada con **un tipo interfaz es una tupla (valor, tipo)**, donde el tipo es quien la está implementando.

```go
type Abser interface {
	Abs() float64 // Para que un tipo sea un Abser debe de implementar todos sus métodos. En este caso, el único método es Abs() que retorna un float64.
}

type MyFloat float64

func (f MyFloat) Abs() float64 {
	if f < 0 {
		return float64(-f)
	}
	return float64(f)
}

type Vertex struct {
	X, Y float64
}

func (v *Vertex) Abs() float64 {
	return math.Sqrt(v.X*v.X + v.Y*v.Y)
}

func main() {
	var a Abser
	fmt.Println(a.Abs()) // Error en tiempo de 
	f := MyFloat(-math.Sqrt2)
	v := Vertex{3, 4}

	a = f  // (Sqrt2, MyFloat)
	fmt.Println(a.Abs()) // Ejecuta la versión de Abs() de MyFloat
	a = &v // (*Vertex{3,4}, *Vertex), implementa Abser
	fmt.Println(a.Abs()) // Ejecuta la versión de Abs() de *Vertex
	
	a = v // Vertex NO implementa Abser, sólo *Vertex lo hace
	fmt.Println(a.Abs()) // Error

```

### Interfaces y Valores Nulos

Al contrario de otros lenguajes de programación, un método **puede tener un receptor nulo** y manejar el caso acordemente. Sin embargo, no se pueden llamar métodos desde una variable interfaz nula (declarada pero sin asignación).

```go
type Abser interface {
	Abs() float64
}

type Vertex struct {
	X, Y float64
}

func (v *Vertex) Abs() float64 {
	if v == nil { // Maneja el caso de que el receptor sea nulo
		return -1.0
	}
	return math.Sqrt(v.X*v.X + v.Y*v.Y)
}

func main() {
	var a Abser
	fmt.Println(a.Abs()) // (nil, nil): a no tiene tipo -> Error en tiempo de ejecución
	var v &Vertex
	a = v // (nil, *Vertex): a tiene tipo pero no valor
	fmt.Println(a.Abs()) // Abs() retorna -1.0, ya que es el caso en que el receptor es nulo
	a = &Vertex{3, 4} // (&Vertex{3, 4}, *Vertex): a tiene tipo y valor
	fmt.Println(a.Abs()) // Se hace el cálculo normal
}
```

### La Interfaz Vacía

La Interfaz vacía `interface{}` está implícitamente implementada por todos los tipos, ya no que requiere que se implemente ningún método. Por tanto, es usada como un **tipo genérico**, para manejar valores de tipo desconocido. Por ejemplo, `fmt.Println()` espera uno o más argumentos de tipo `interface{}`

```go
var i interface{}
i = 42 // Ok
i = "hello" // También Ok
```

### Stringer

Stringer es una interfaz usada por `fmt` (y varios otros paquetes) para saber la representación en texto del tipo que la implemente:
```go
type Person struct {
	Name string
	Age  int
}

// String() es el único método necesario para implementar
// la interfaz Stringer
func (p Person) String() string {
	return fmt.Sprintf("%v (%v años)", p.Name, p.Age)
}

func main() {
	a := Person{"Arthur Dent", 42}
	fmt.Println(a)
}
```
### Chequeo de Tipos

Se puede chequear si el valor de una interfaz es de un tipo determinado

```go
var i interface{} = "hello"

s := i.(string) // Verifica si el valor de i es un string, y lo asigna a s
fmt.Println(s)

s, ok := i.(string) // ok es true
fmt.Println(s, ok)

f, ok := i.(float64) // ok es false ya que i no es un float64, y a f se le asigna el valor 0 del tipo (0.0 en este caso)
fmt.Println(f, ok)

f = i.(float64) // Si no se incluye un ok de retorno, se lanza un error en tiempo de ejecucion
fmt.Println(f)

// Switch de chequeo, hace algo diferente dependiendo del tipo
switch v := i.(type) {
	case int:
		fmt.Printf("El doble de %v es %v\n", v, v*2)
	case string:
		fmt.Printf("La longitud de %q es %v bytes\n", v, len(v))
	default:
		fmt.Printf("Cualquier otro tipo", v) // El tipo de v será el mismo que i
}
```


## Librerías

* [[Golang Backend Frameworks]]