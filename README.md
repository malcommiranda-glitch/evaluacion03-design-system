# DS-SaludTec · Sistema de Diseño (Evaluación 04)

![Figma](https://img.shields.io/badge/Figma-DS--Miranda--Eval03-F24E1E?logo=figma&logoColor=white)
![WCAG 2.2](https://img.shields.io/badge/WCAG-2.2%20AA-005A9C)
![DTCG](https://img.shields.io/badge/DTCG-2025.10-6E40C9)
![Estado](https://img.shields.io/badge/estado-entregado-brightgreen)

Sistema de diseño para la aplicación de reservas médicas **SaludTec**: auditoría del prototipo inicial, variables (*design tokens*), componentes accesibles (`Button`, `Input`, `Card`) y la pantalla de prueba `"Reservar cita"`. Curso *Diseño de Interfaces de Programación Avanzado* · Tecsup · Ciclo V · Alumno: **Miranda**.

## Tabla de contenidos
1. [Enlace a Figma](#enlace-a-figma)
2. [Estructura del archivo (3 páginas)](#estructura-del-archivo-3-páginas)
3. [Auditoría y variables](#auditoría-y-variables)
4. [Tipografía y fundamentos](#tipografía-y-fundamentos)
5. [Componentes](#componentes)
6. [Pantalla Reservar cita](#pantalla-reservar-cita)
7. [Tokens DTCG](#tokens-dtcg)
8. [Arquitectura](#arquitectura)
9. [Bitácora de IA](#bitácora-de-ia)
10. [Criterios de verificación](#criterios-de-verificación)
11. [Plan de commits](#plan-de-commits)
12. [Conclusión](#conclusión)

## Enlace a Figma
[Abrir el archivo DS-Miranda-Eval03 en Figma (permiso: can view)](https://www.figma.com/design/hTUP8sTaPZCMeDvqRygZbP/Untitled?node-id=0-1&t=MclE0BJHxobfhuJp-1)

## Estructura del archivo (3 páginas)
Debido a la limitación de páginas por archivo del plan **Free de Figma**, el archivo `DS-Miranda-Eval03` se organiza en **3 páginas** (con permiso *can view*):

| Página | Contenido |
|---|---|
| 1. Cover | Portada, datos del alumno, curso y enlace del sistema |
| 2. Fundamentos | Inventario, análisis de contrastes WCAG 2.2, variables, estilos tipográficos y espaciado |
| 3. Componentes + Pantalla de prueba | `Button`, `Input`, `Card` y pantalla `"Reservar cita"` (390 × 844) organizados en *Sections* |

## Auditoría y variables
El prototipo presenta múltiples valores cercanos en colores, radios y tamaños de texto para un número reducido de roles funcionales, además de combinaciones de contraste que no alcanzan los umbrales WCAG 2.2 (`4.5:1` en texto normal según 1.4.3 y `3:1` en bordes/elementos no textuales según 1.4.11, destacando casos como `#2B7BD6` sobre blanco).

La arquitectura separa **`Primitives`** (valores base en color y dimensiones) de **`Tokens`** (tokens semánticos vinculados mediante **alias** hacia `Primitives`, evitando valores hexadecimales directos en los tokens semánticos).

![Colección Primitives en Figma](img/01-primitives.png)
![Colección Tokens con alias a Primitives](img/02-tokens-alias.png)

## Tipografía y fundamentos
Se define una escala tipográfica modular con base `16` y razón `1.25` (`16 × 1.25^n`), redondeada a múltiplos de rejilla de `4 px` con *line-height* en múltiplos de `4 px`, junto con las escalas de espaciado (`space/4` a `space/48`), radios (`radius/sm`, `radius/md`, `radius/lg`) y elevación (`Elevation/1`).

![Colección Spacing en Figma](img/03-spacing.png)

## Componentes
- **Button:** 12 variantes (`Primary`, `Secondary`, `Ghost` × `Default`, `Hover`, `Focus`, `Disabled`), propiedades `Label`, `Show icon` e `Icon`, *Auto Layout* con `Hug contents`, alto de `44 px` (WCAG 2.5.8) y anillo de foco visible de `2 px` (WCAG 2.4.7).
- **Input:** 5 estados (`Default`, `Focus`, `Filled`, `Error`, `Disabled`) y propiedades de texto/visibilidad; el estado `Error` combina borde/texto de error con **ícono y mensaje** explícito para no depender únicamente del color (WCAG 1.4.1).
- **Card:** variantes de *Layout* (`Vertical` y `Horizontal`), propiedades booleanas (`Show image`, `Show actions`), superficie con tokens, radio `radius/lg`, `Elevation/1` e instancias reutilizadas de `Button`.

## Pantalla Reservar cita
Frame móvil de **390 × 844** estructurado con *Auto Layout* vertical, *padding* `space/24`, *gap* `space/16` y fondo