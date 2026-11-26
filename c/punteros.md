# Punteros

Un **puntero** es una variable que guarda una dirección de memoria. Esa dirección permite acceder a otra variable y, si está permitido, modificarla.

```c
int edad = 25;
int *p = &edad;
```

Aquí ocurren dos cosas:

- `&edad` obtiene la dirección de memoria de `edad`.
- `p` guarda esa dirección. Como se declara `int *p`, apunta a un `int`.

Puedes imaginarlo así:

```text
p ──────► edad
          ┌────┐
          │ 25 │
          └────┘
```

El operador `*` tiene dos usos relacionados. En una declaración, indica que la variable es un puntero. En una expresión, permite acceder al valor apuntado:

```c
int edad = 25;
int *p = &edad;

printf("%d\n", edad);  // 25: lee edad directamente
printf("%d\n", *p);    // 25: lee edad a través de p
```

A esa segunda operación se la llama *desreferenciar* el puntero.

### Modificar una variable mediante un puntero

Si asignas un valor a `*p`, cambias la variable a la que apunta:

```c
int edad = 25;
int *p = &edad;

*p = 30;

printf("%d\n", edad);  // 30
```

`p` sigue apuntando a `edad`; lo que cambia es el contenido de `edad`.

También puedes hacer que el puntero apunte a otra variable:

```c
int a = 10;
int b = 20;
int *p = &a;

p = &b;       // Ahora p apunta a b
*p = 50;      // Cambia b

printf("%d, %d\n", a, b);  // 10, 50
```

Fíjate en la diferencia: `p = &b` cambia la dirección guardada en `p`, mientras que `*p = 50` cambia el valor guardado en esa dirección.

### Pasar un puntero a una función

En C, una función recibe copias de sus argumentos. Para que pueda modificar una variable del código que la llama, puedes pasarle su dirección:

```c
#include <stdio.h>

void aumentar(int *numero)
{
    *numero = *numero + 1;
}

int main(void)
{
    int valor = 5;

    aumentar(&valor);

    printf("%d\n", valor);  // 6
    return 0;
}
```

La función recibe una copia de la dirección de `valor`. Al escribir en `*numero`, modifica el `valor` original.

### Recorrer un array

Un puntero también puede recorrer los elementos de un array:

```c
int numeros[] = {10, 20, 30};
int *p = numeros;  // Apunta al primer elemento

printf("%d\n", *p);  // 10

p++;                 // Avanza al siguiente int
printf("%d\n", *p);  // 20

p++;
printf("%d\n", *p);  // 30
```

Al hacer `p++`, el puntero avanza al siguiente elemento, teniendo en cuenta el tamaño de un `int`. Esto conecta con tu ejemplo inicial:

```c
*b++ = *a++;
```

En cada vuelta, copia el valor apuntado por `a` a la posición apuntada por `b` y avanza ambos punteros al siguiente elemento. Es equivalente, en ese contexto, a:

```c
*b = *a;
a++;
b++;
```

### El puntero `NULL`

`NULL` representa un puntero que no apunta a un objeto válido. Puede usarse para indicar que todavía no hay un destino:

```c
int *p = NULL;

if (p != NULL) {
    printf("%d\n", *p);
}
```

No debes acceder a `*p` mientras `p` sea `NULL`. Del mismo modo, un puntero debe apuntar a un objeto válido antes de desreferenciarlo.

En los ejemplos que usan `printf` o `NULL`, incluye `<stdio.h>` al principio del programa.