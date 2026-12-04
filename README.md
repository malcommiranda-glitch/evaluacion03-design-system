# DS-SaludTec · Sistema de Diseño (Evaluación 03 / 04)

![Figma](https://img.shields.io/badge/Figma-DS--Miranda--Eval03-F24E1E?logo=figma&logoColor=white)
![WCAG 2.2](https://img.shields.io/badge/WCAG-2.2%20AA-005A9C)
![DTCG](https://img.shields.io/badge/DTCG-2025.10-6E40C9)
![Estado](https://img.shields.io/badge/estado-completado-2E7D32)

Sistema de diseño para la aplicación de reservas médicas **SaludTec**: auditoría del prototipo inicial, variables (*design tokens*), componentes accesibles (`Button`, `Input`, `Card`) y la pantalla de prueba `"Reservar cita"`. Curso *Diseño de Interfaces de Programación Avanzado* · Tecsup · Ciclo II · Alumno: **Miranda**.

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
Debido a la limitación del número de páginas por archivo en el plan **Free de Figma**, el archivo `DS-Miranda-Eval03` se organiza en **3 páginas** (con permiso *can view*):

| Página | Contenido |
|---|---|
| 1. Cover | Portada, datos del alumno, curso y enlace del sistema |
| 2. Fundamentos | Inventario, análisis de contrastes WCAG 2.2, variables, estilos tipográficos y espaciado |
| 3. Componentes + Pantalla de prueba | `Button`, `Input`, `Card` y pantalla `"Reservar cita"` (`390 × 844`), separados en *Sections* |

## Auditoría y variables

### Inventario del prototipo
| Categoría | Valores encontrados | N.° de variantes | Valor propuesto para el sistema |
|---|---|---|---|
| Azul de acción y enlace | `#2B7BD6` · `#1A73E8` · `#3D8BFD` | 3 | `blue/700` `#1F5FAE` (`color/bg/primary` y `color/text/link`) |
| Rojo (Cancelar / error) | `#E53935` | 1 | `red/700` `#C62828` (`color/feedback/error`) |
| Verde (badge) | `#43A047` | 1 | `green/700` `#2E7D32` (`color/feedback/success`) |
| Títulos | `#222222` · `#1A1A1A` · `#333333` | 3 | `gray/900` `#1A1A1A` (`color/text/default`) |
| Texto de ayuda | `#9E9E9E` | 1 | `gray/500` `#6B6B6B` (`color/text/muted`) |
| Borde de inputs | `#D9D9D9` · `#CCCCCC` | 2 | `gray/300` `#8A8A8A` (`color/border/default`) |
| Blanco (texto/fondo) | `#FFFFFF` | 1 | `gray/0` `#FFFFFF` (`color/bg/surface`, `color/text/on-primary`) |
| Radios | `4` · `6` · `8` · `12` | 4 | `radius/sm` `4` · `radius/md` `8` · `radius/lg` `12` (`6` absorbido en `md`) |
| Tamaños de texto | `13` · `14` · `15` · `17` · `18` · `22` · `26` · `30` | 8 | 8 *Text styles* (ver sección de Tipografía y fundamentos) |

El prototipo concentra múltiples valores cercanos para pocos roles funcionales. Conviene unificar cada rol con un valor consistente y tokens semánticos vinculados por alias.

### Contrastes del prototipo (WCAG 2.2)
Umbrales de referencia: `4.5:1` para texto normal (WCAG 1.4.3) y `3:1` para bordes y componentes/elementos gráficos no textuales (WCAG 1.4.11). Los tamaños de `13–17 px` no califican como texto grande.

| Combinación | Ratio estimado | Umbral | Estado |
|---|---:|:---:|---|
| Texto `#FFFFFF` sobre botón Reservar `#2B7BD6` | ~4.28:1 | 4.5:1 | No cumple (verificado en WebAIM) |
| Texto `#FFFFFF` sobre botón Confirmar `#1A73E8` | ~4.51:1 | 4.5:1 | Margen ajustado (verificado en WebAIM) |
| Texto `#FFFFFF` sobre botón Cancelar `#E53935` | ~4.23:1 | 4.5:1 | No cumple (verificado en WebAIM) |
| Texto `#FFFFFF` sobre badge `#43A047` | ~3.30:1 | 4.5:1 | No cumple (verificado en WebAIM) |
| Título `#222222` sobre `#FFFFFF` | ~15.91:1 | 4.5:1 | Cumple (verificado en WebAIM) |
| Título `#1A1A1A` sobre `#FFFFFF` | ~17.40:1 | 4.5:1 | Cumple (verificado en WebAIM) |
| Título `#333333` sobre `#FFFFFF` | ~12.63:1 | 4.5:1 | Cumple (verificado en WebAIM) |
| Ayuda `#9E9E9E` sobre `#FFFFFF` | ~2.68:1 | 4.5:1 | No cumple (verificado en WebAIM) |
| Borde `#D9D9D9` sobre `#FFFFFF` | ~1.41:1 | 3:1 | No cumple (verificado en WebAIM) |
| Borde `#CCCCCC` sobre `#FFFFFF` | ~1.61:1 | 3:1 | No cumple (verificado en WebAIM) |
| Enlace `#3D8BFD` sobre `#FFFFFF` | ~3.33:1 | 4.5:1 | No cumple (verificado en WebAIM) |

El caso más engañoso es `#2B7BD6` (azul corporativo que a simple vista parece suficiente, pero no alcanza `4.5:1` con texto blanco).

![WebAIM Contrast Checker — Caso inicial / bajo contraste](img/webaim-antes.png)
![WebAIM Contrast Checker — Contraste aprobado en el sistema](img/webaim-despues.png)

### Arquitectura de variables (`Primitives` y `Tokens`)
- **`Primitives` (12 colores):** `gray` (`0`, `50`, `100`, `200`, `300`, `500`, `900`), `blue` (`600` `#2B7BD6`, `700` `#1F5FAE`, `800` `#174B8C`), `red` (`700` `#C62828`) y `green` (`700` `#2E7D32`).
- **`Tokens` (14 tokens semánticos, todos alias):**
  - `bg`: `color/bg/canvas` (`gray/50`), `color/bg/surface` (`gray/0`), `color/bg/primary` (`blue/700`), `color/bg/primary-hover` (`blue/800`), `color/bg/disabled` (`gray/100`).
  - `text`: `color/text/default` (`gray/900`), `color/text/muted` (`gray/500`), `color/text/on-primary` (`gray/0`), `color/text/link` (`blue/700`).
  - `border`: `color/border/default` (`gray/300`), `color/border/focus` (`blue/600`), `color/border/disabled` (`gray/200`).
  - `feedback`: `color/feedback/error` (`red/700`), `color/feedback/success` (`green/700`).

**¿Por qué usar `color/bg/primary` y no `blue/700` ni un hex directo?**
1. **Cambio de marca:** al vincular componentes a un token semántico (`color/bg/primary`), actualizar el alias o el primitivo propaga el cambio de forma centralizada sin buscar capas sueltas con hexadecimales fijos.
2. **Temas / modos:** un token semántico representa el *rol* funcional y puede reasignarse por modo sin duplicar componentes.

![Colección Primitives en Figma](img/01-primitives.png)
![Colección Tokens con alias a Primitives](img/02-tokens-alias.png)
![Escalabilidad en Figma](img/04-escalabilidad.png)

## Tipografía y fundamentos

### Escala modular (`base = 16`, `razón = 1.25`)
| `n` | `16 × 1.25^n` | Redondeo (rejilla 4 px) | Line-height (múltiplo de 4) |
|---:|---:|---:|---:|
| `1` | `20.00` | `20` | `28` |
| `2` | `25.00` | `24` | `32` |
| `3` | `31.25` | `32` | `40` |
| `4` | `39.06` | `40` | `48` |

### Mapeo de tamaños del prototipo a estilos tipográficos (`Inter`)
| Tamaño original | Estilo asignado | Criterio de asignación |
|---|---|---|
| `13 px` | `Caption` (`12/16`) | Texto auxiliar; se unifica por función a `12/16` alineado a rejilla de `4 px` |
| `14 px` | `Body/Small` (`14/20`) | Coincide con la escala base pequeña |
| `15 px` | `Body/Small` Medium (`14/20`) | Texto de botón; `14/20` encaja en altura de `44 px` con *padding* `space/12` |
| `17 px` | `Body/Default` (`16/24`) | Texto de lectura; se asigna a `16/24` por función |
| `18 px` | `Body/Large` (`18/28`) | Coincide con el nivel superior de cuerpo |
| `22 px` | `Heading/H3` (`20/28`) | Subtítulo / encabezado menor (`n = 1` redondeado a `20`) |
| `26 px` | `Heading/H2` (`24/32`) | Título de sección (`n = 2` redondeado a `24`) |
| `30 px` | `Heading/H1` (`32/40`) | Título principal de pantalla (`n = 3` redondeado a `32`) |

*(Nota: `Heading/Display` `40/48` queda reservado para portadas o encabezados destacados).*

### Espaciado, radios y elevación
- **Spacing (`space/*`):** `4`, `8`, `12`, `16`, `24`, `32`, `48` px.
- **Radius (`radius/*`):** `radius/sm` (`4`), `radius/md` (`8`), `radius/lg` (`12`).
- **Elevation/1:** sombra sutil (`Y`, *blur*, opacidad) aplicada a superficies elevadas como `Card`.

![Colección Spacing en Figma](img/03-spacing.png)
![Specimen tipográfico](img/05-specimen.png)

## Componentes

### Diagnóstico de `"btn azul copia 3"`
| # | Problema detectado | Impacto | Corrección en el sistema |
|---|---|---|---|
| 1 | Sin *Auto Layout* (posiciones manuales) | El texto se desalinea o desborda al cambiar la etiqueta | Activar *Auto Layout* (`Shift + A`) con *padding* y *gap* con tokens |
| 2 | Dimensiones fijas (`Fixed`) | Recorta textos largos o queda justo en el área táctil | Usar `Hug contents` (o `Fill` según contexto) y alto mínimo de `44 px` |
| 3 | Color fijo sin variable | Difícil de mantener y auditar | Vincular a `color/bg/primary` y `color/text/on-primary` |
| 4 | Contraste insuficiente en el origen (`#2B7BD6`) | Dificultad de lectura | Usar azul con contraste verificado en WebAIM |
| 5 | Radio suelto (`6 px`) | Rompe la escala de bordes | Usar `radius/md` (`8 px`) |
| 6 | Tipografía sin *Text style* (`15 px`) | Inconsistencia tipográfica | Aplicar estilo tipográfico definido |
| 7 | Sin estados (`Hover`, `Focus`, `Disabled`) | Falta retroalimentación y foco visible (WCAG 2.4.7) | Definir variantes por `Type` y `State` con anillo de foco de `2 px` |
| 8 | Copias duplicadas (`copia`, `copia 2`, `copia 3`) | Duplicidad y desincronización | Centralizar en un *Component Set* e instancias |

### Especificación resumida de componentes
- **Button:** 12 variantes (`Primary`, `Secondary`, `Ghost` × `Default`, `Hover`, `Focus`, `Disabled`), propiedades `Label` (texto), `Show icon` (booleano) e `Icon` (*instance swap*), *Auto Layout* horizontal con `Hug contents`, alto de `44 px` (cumple holgadamente `24 × 24 px` de WCAG 2.5.8) y anillo de foco de `2 px` (`color/border/focus`, WCAG 2.4.7).
- **Input:** 5 estados (`Default`, `Focus`, `Filled`, `Error`, `Disabled`) y propiedades `Label`, `Placeholder`, `Helper`, `Show helper` y `Show icon`. En `Error` combina color/borde con **ícono y mensaje** (p. ej., `"Ingrese un DNI de 8 dígitos"`) para cumplir WCAG 1.4.1 sin depender solo del color.
- **Card:** variantes de `Layout` (`Vertical` y `Horizontal`), propiedades booleanas `Show image` y `Show actions`, superficie `color/bg/surface`, radio `radius/lg`, `Elevation/1` e instancias de `Button`.

### Variante vs. propiedad *boolean*
- **Si cada opción fuera variante:** `3 (Type) × 4 (State) × 2 (Icon) = 24 variantes`, lo que multiplica el mantenimiento.
- **Con `Show icon` como *boolean*:** se mantienen **12 variantes** y se activa/oculta el ícono mediante propiedad booleana.
- **Regla práctica:** usar *boolean* para mostrar/ocultar elementos sin cambiar la estructura, y *variante* cuando cambia la estructura o distribución del *layout* (como `Layout = Vertical | Horizontal` en `Card`).

![Button component set](img/06-button.png)
![Detach instance](img/07-detach.png)

## Pantalla Reservar cita
Frame de **390 × 844** con *Auto Layout* vertical, *padding* `space/24`, *gap* `space/16` y fondo `color/bg/canvas`, integrando encabezado, campos de `Input`, tarjetas de `Card` y botón de acción con variables y estilos vinculados.

| Elemento en pantalla | Componente / estilo base | Tokens / variables clave |
|---|---|---|
| Título `"Reserva tu cita"` | `Heading/H1` | `color/text/default` |
| Campo `"Paciente"` | `Input` (`Default`) | `color/border/default`, `color/text/muted`, `radius/md` |
| Campo `"DNI"` | `Input` (`Error`) | `color/feedback/error` + ícono y mensaje |
| Campo `"Fecha"` | `Input` (`Default`, con ícono) | `color/border/default`, `radius/md` |
| Tarjeta médica (`Card`) | `Card` (`Horizontal`) | `color/bg/surface`, `radius/lg`, `Elevation/1`, instancias de `Button` |
| Botón principal de confirmación | `Button` (`Primary`) | `color/bg/primary`, `color/text/on-primary`, `radius/md` |

![Pantalla Reservar cita](img/08-pantalla.png)
![Selection colors](img/09-selection-colors.png)

## Tokens DTCG
El archivo [`tokens/tokens.json`](tokens/tokens.json) sigue la estructura **DTCG 2025.10** con grupos, `$type`, `$value`, `$description` y referencias de alias (`{Primitives...}`):

| Concepto DTCG | Función en la especificación | Ejemplo en el proyecto |
|---|---|---|
| **Grupo** | Agrupa tokens o subgrupos sin `$value` propio; puede heredar `$type` | `"Spacing": { "$type": "dimension", ... }` |
| **`$value`** | Valor del token según su tipo (`color` o `dimension`) | `{"value": 8, "unit": "px"}` |
| **`$type`** | Define el tipo de dato del token o grupo | `"$type": "color"` |
| **`$description`** | Documentación breve del propósito del token | `"Fondo de acciones primarias"` |
| **Alias** | Referencia a otro token mediante ruta entre llaves | `"{Primitives.color.blue.700}"` |

## Arquitectura
```mermaid
flowchart LR
    A[Primitives] --> B[Tokens semánticos]
    B --> C[Button]
    B --> D[Input]
    B --> E[Card]
    E --> C
    C --> F[Pantalla Reservar cita]
    D --> F
    E --> F
```

## Bitácora de IA
| # | Pregunta | IA usada | ¿Qué propuso la IA? | Decisión | ¿Por qué? |
| - | -------- | -------- | ------------------- | :------: | --------- |
| 1 | P1 | Claude | Inventario inicial, análisis de contrastes y propuesta de paleta | Corrigió | Se contrastaron ratios con criterios WCAG 2.2 y medición en WebAIM |
| 2 | P1 | Claude | Estructura de colecciones `Primitives` y `Tokens` con alias | Corrigió | Se verificó en Figma que los tokens semánticos usen alias y no valores fijos |
| 3 | P2 | Claude | Escala modular `16 × 1.25^n`, mapeo tipográfico y diagnóstico del botón | Corrigió | Se revisaron redondeos a múltiplos de 4 px y comportamiento en lienzo |
| 4 | P2 | Claude | Variantes, propiedades y foco de `Button` | Corrigió | Se validaron menús/atajos y requisitos de accesibilidad (WCAG 2.4.7 y 2.5.8) |
| 5 | P3 | Claude | Especificación de `Input`, `Card`, pantalla `Reservar cita` y prueba de *detach* | Corrigió | Se verificó error con ícono + texto (WCAG 1.4.1) y vínculos de variables |
| 6 | P3 | Claude | Comparación variante vs. *boolean* y guía de revisión con IA | Corrigió | Se comprobó el cálculo de variantes (24 vs. 12) y los límites de revisión visual |

## Criterios de verificación
- [x] 1. Contraste de texto ≥ 4.5:1 (WCAG 1.4.3) verificado en WebAIM.
- [x] 2. Contraste de bordes y foco ≥ 3:1 (WCAG 1.4.11) verificado en WebAIM.
- [x] 3. Tokens semánticos definidos como alias a `Primitives`.
- [x] 4. Sin colores sueltos fuera de variables en el frame de la pantalla (`Selection colors`).
- [x] 5. Estilos tipográficos y escalas (`Spacing`, `Radius`, `Elevation/1`) aplicadas.
- [x] 6. `Button` con variantes, propiedades, *Hug contents* y foco visible (WCAG 2.4.7).
- [x] 7. Áreas interactivas con tamaño adecuado ≥ 24 × 24 px (WCAG 2.5.8).
- [x] 8. Estado de error con ícono y mensaje descriptivo además del color (WCAG 1.4.1).

## Plan de commits
1. `chore: estructura inicial (tokens/, img/, README.md)`
2. `docs: auditoría de inventario y contrastes (P1)`
3. `feat(tokens): agregar variables Primitives y Tokens semánticos con alias (P1)`
4. `docs(p2): documentar escala tipográfica, spacing/radius y componente Button`
5. `docs(p3): documentar Input, Card, pantalla Reservar cita y prueba de detach`
6. `docs(p4): completar bitácora de IA, checklist de verificación y conclusión`

## Conclusión
El desarrollo de DS-SaludTec muestra que un sistema de diseño sólido depende de decisiones estructurales comprobadas y no de aceptar sin revisión lo que sugiera inicialmente una herramienta de inteligencia artificial. Organizar `Primitives` y `Tokens` mediante alias permite mantener coherencia y facilitar cambios centralizados sin reescribir cada componente. Asimismo, aplicar *Auto Layout* con `Hug contents` evita que los textos se recorten cuando cambian de longitud y ayuda a respetar el tamaño mínimo de objetivo táctil de `24 × 24 px` (WCAG 2.2, 2.5.8), mientras que usar propiedades *boolean* (`Show icon`) evita inflar innecesariamente el conjunto de variantes. De igual modo, mantener las instancias vinculadas sin recurrir a `Detach instance` protege la herencia del sistema, y acompañar los errores del `Input` con ícono y texto explícito cumple WCAG 1.4.1 sin depender únicamente del color. En este proceso, la IA ayudó a estructurar borradores y tablas con rapidez, pero la verificación en Figma, en WebAIM y frente a los criterios del curso es lo que valida la entrega.