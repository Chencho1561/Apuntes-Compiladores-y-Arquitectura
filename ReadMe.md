# Compiladores e intérpretes

Apuntes en español sobre cómo se traduce y ejecuta el código, desde el análisis del código fuente hasta las instrucciones del procesador.

**[Leer los apuntes en PDF](out/main.pdf)** · [Ver el fuente LaTeX](main.tex)

## Contenido

- **Compiladores.** Análisis léxico, sintáctico y semántico, representación intermedia, optimización, generación de código y enlazado.
- **Intérpretes.** Ejecución directa del árbol sintáctico, bytecode, máquinas virtuales y compilación JIT.
- **Ejemplos prácticos.** Compilación con Clang, plantillas de C++, bytecode de CPython y proyectos con CMake y Ninja.
- **Arquitectura de computadores.** Procesadores, jerarquía de memoria y su relación con la ejecución de programas.

## Generar el PDF

Necesitas una distribución de LaTeX con XeLaTeX y `latexmk`, como TeX Live o MacTeX. Desde la raíz del repositorio, ejecuta:

```sh
latexmk -xelatex -outdir=out main.tex
```

El PDF se genera en `out/main.pdf`. El documento toma las figuras de [`Imagenes/`](Imagenes/).
