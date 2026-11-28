# FORM-IC-01-Investigaci-n-Individual


Investigación individual de Aplicaciones Distribuidas (ISR-701). El caso propuesto es la migración de un servicio de procesamiento de eventos de Grab con Apache Kafka.

## Archivos

- `Doc/main.tex` contiene la carátula, los cinco apartados del análisis, las evidencias y las referencias.
- `Doc/referencias.bib` contiene la fuente oficial y las dos referencias académicas verificadas.
- `evidencias/` guarda la captura anotada de la fuente principal.
- `sga.tex` es la plantilla para la ficha de una página con el enlace completo al repositorio.

## Compilación

Se requiere una distribución LaTeX como MiKTeX o TeX Live con pdfLaTeX, Biber, Babel para español y los paquetes `biblatex`, `biblatex-ieee`, `geometry`, `graphicx`, `xcolor` y `hyperref`. Ejecuta desde la raíz del repositorio:

```text
cd Doc
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

El resultado es `Doc/main.pdf`. Antes de publicarlo, verifica que los cinco apartados del análisis ocupen una página y que las evidencias se vean completas. La plantilla coloca las evidencias en una página aparte para mantener el análisis en una página.

Desde la raíz del repositorio, para generar la ficha del SGA, completa los datos en `sga.tex` y ejecuta `pdflatex sga.tex`. Comprueba que `sga.pdf` tenga una sola página y que la URL aparezca completa en una línea y abra sin iniciar sesión. Sube únicamente esa ficha al SGA. Publica en el repositorio las fuentes del análisis, las referencias, las capturas y `main.pdf`.
