# Control de Computadoras del Laboratorio

**Estudiante:** Gabriel Burgos Martínez
**Matrícula:** 2026-1768

![foto de mi programa](foto.png.png)

## Descripción del caso
Programa para controlar las PCs de un laboratorio. Permite asignar,
liberar, reportar daño, reparar y cambiar la RAM de cada PC.

## Datos de entrada
- Cantidad de PCs (mínimo 3)
- Código, marca y RAM de cada PC
- Opción del menú y número de la PC

## Proceso
Se guardan las PCs en un vector y con un menú se aplican las acciones
según su estado: disponible, ocupada o dañada. Se valida que la RAM
sea mayor que 0.

## Salida
Mensajes de confirmación o error y el listado de todas las PCs con
su código, marca, RAM y estado.
