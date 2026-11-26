# Compresor de texto en ensamblador

Compresor y descompresor de texto en ensamblador del MC88110, con un algoritmo parecido a LZ77.

Es una práctica individual de *Estructura de Computadores* (Ingeniería Informática, UPM).

## Herramientas

Ensamblador del MC88110 y el emulador de la asignatura.

## Cómo funciona

Cuando un trozo del texto ya ha salido antes, se sustituye por una referencia (posición, longitud) a donde apareció. Solo merece la pena si la coincidencia mide al menos 4 caracteres, porque una referencia ocupa 3 bytes. Un mapa de bits indica qué es carácter normal y qué es referencia. Las subrutinas reciben los parámetros por la pila, y hay una que comprime, descomprime y comprueba que el resultado sea igual al original.

## Requisitos

- El emulador del MC88110 de la asignatura
