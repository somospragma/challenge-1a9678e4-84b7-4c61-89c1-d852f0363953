# Desarrollo de una calculadora utilizando TDD

El equipo de desarrollo necesita mejorar sus habilidades en Test-Driven Development (TDD) para asegurar que el código sea robusto y confiable desde el inicio. La tarea es desarrollar una clase de calculadora con pruebas unitarias utilizando el ciclo rojo-verde-refactor. La calculadora debe ser capaz de realizar operaciones básicas como suma, resta, multiplicación y división. El objetivo es que los desarrolladores comprendan y apliquen el proceso de TDD para crear un código limpio y mantenible.

## Informacion General

| Campo | Valor |
|-------|-------|
| **Tema** | TDD con ciclo rojo-verde-refactor |
| **Nivel** | junior-l2 |
| **Tipo** | practical |
| **Tiempo estimado** | 3-4 horas |

## Fases del Reto

### Fase 0: Configuración del Proyecto

**Objetivo:** Obtener el proyecto base funcional enviando el Código Base a un asistente de IA, que lo analizará, corregirá errores y generará un ZIP listo para usar.

**Tiempo estimado:** 15-30 minutos

**Instrucciones:**

- Asegúrate de tener instalado para ejecutar el proyecto: Un IDE o editor de código.
- Copia todo el contenido del campo **Código Base** de este reto — incluyendo el texto de instrucciones que aparece al inicio.
- Abre un asistente de IA (Claude en claude.ai, ChatGPT o Gemini — se recomienda Claude), pega el contenido copiado en el chat y envíalo.
- El asistente analizará los archivos, corregirá errores y generará un archivo ZIP descargable. Descárgalo y extráelo en la carpeta donde quieras trabajar.
- Verifica que el proyecto arranca sin errores.

**Entregable:** El proyecto compila/arranca sin errores.

<details>
<summary>Pistas de conocimiento</summary>

- Copia el Código Base completo incluyendo el texto de instrucciones al inicio — esas instrucciones le indican al asistente exactamente qué hacer con los archivos.
- Si el asistente no genera el ZIP automáticamente al terminar el análisis, escríbele: "genera el ZIP ahora".
- Si el proyecto tiene errores al arrancar, comparte el mensaje de error con el mismo asistente para que lo corrija.

</details>

### Fase 1: Definir el problema y escribir la primera prueba

**Objetivo:** Identificar las operaciones que la calculadora debe soportar y escribir la primera prueba unitaria.

**Tiempo estimado:** 45 minutos

**Instrucciones:**

- Identifica las operaciones básicas que la calculadora debe soportar (suma, resta, multiplicación, división).
- Escribe la primera prueba unitaria para una de estas operaciones, esperando que falle inicialmente (ciclo rojo).

**Entregable:** Una prueba unitaria escrita que falla inicialmente.

<details>
<summary>Pistas de conocimiento</summary>

- Recuerda que en TDD, las pruebas se escriben antes del código.
- Piensa en los casos de prueba que podrían fallar y cómo eso te ayudará a escribir el código necesario.

</details>

### Fase 2: Implementar el código mínimo para pasar la prueba

**Objetivo:** Escribir el código mínimo necesario para que la prueba unitaria pase (ciclo verde).

**Tiempo estimado:** 30 minutos

**Instrucciones:**

- Escribe el código mínimo necesario para que la prueba unitaria pase.
- Asegúrate de que la prueba ahora pasa sin errores.

**Entregable:** Código mínimo que hace que la prueba unitaria pase.

<details>
<summary>Pistas de conocimiento</summary>

- En TDD, el objetivo es escribir el código más simple posible que haga que la prueba pase.
- No te preocupes por la calidad del código en esta fase; solo asegúrate de que la prueba pase.

</details>

### Fase 3: Refactorizar el código

**Objetivo:** Mejorar la calidad del código sin cambiar su comportamiento.

**Tiempo estimado:** 45 minutos

**Instrucciones:**

- Refactoriza el código para mejorar su calidad y legibilidad.
- Asegúrate de que todas las pruebas unitarias sigan pasando después del refactoring.

**Entregable:** Código refactorizado con todas las pruebas unitarias pasando.

<details>
<summary>Pistas de conocimiento</summary>

- Busca oportunidades para mejorar la legibilidad y mantenibilidad del código.
- Asegúrate de que el comportamiento del código no cambie después del refactoring.

</details>

### Fase 4: Escribir pruebas adicionales y repetir el ciclo

**Objetivo:** Escribir pruebas adicionales para cubrir más casos de uso y repetir el ciclo rojo-verde-refactor.

**Tiempo estimado:** 60 minutos

**Instrucciones:**

- Escribe pruebas unitarias adicionales para cubrir más casos de uso de la calculadora.
- Repite el ciclo rojo-verde-refactor para cada nueva prueba.

**Entregable:** Pruebas unitarias adicionales escritas y código refactorizado para pasar todas las pruebas.

<details>
<summary>Pistas de conocimiento</summary>

- Piensa en diferentes casos de uso y edge cases que podrían surgir.
- Asegúrate de que el código sea robusto y mantenible después de cada iteración.

</details>

## Dimensiones Evaluadas

- **queEs**: ¿Qué es Test-Driven Development (TDD) y por qué es importante en el desarrollo de software?
- **paraQueSirve**: ¿Para qué sirve escribir pruebas unitarias antes del código en TDD?
- **comoSeUsa**: ¿Cómo se aplica el ciclo rojo-verde-refactor en TDD?
- **erroresComunes**: ¿Cuáles son algunos errores comunes al aplicar TDD y cómo se pueden evitar?
- **queDecisionesImplica**: ¿Qué decisiones implica el proceso de refactorización en TDD?

## Criterios de Evaluacion

- Escribir una prueba unitaria que falla inicialmente.
- Escribir el código mínimo para que la prueba pase.
- Refactorizar el código para mejorar su calidad.
- Escribir pruebas adicionales para cubrir más casos de uso.
- Repetir el ciclo rojo-verde-refactor para cada nueva prueba.

---

*Reto generado automaticamente por Challenge Generator - Pragma*
