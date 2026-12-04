# Coevaluación de Exposiciones -- GA-EXP-02 (ISR-701 Aplicaciones Distribuidas)

Repositorio público para la entrega del informe individual de coevaluación de exposiciones correspondiente a la **Guía-Rúbrica GA-EXP-02 - FORM** (SPA 2026-2027, Paralelo B).

- **Estudiante evaluador:** Macías Vásquez César Abrahan
- **Equipo propio (excluido):** BCM (`T4 -- Sockets TCP y UDP, y WebSockets`)

## Estructura del repositorio

```text
.
├── README.md                  # Instrucciones de compilación y estructura
├── .gitignore                 # Excluye archivos auxiliares de LaTeX (conserva los .pdf)
├── informe.tex                # Documento principal en LaTeX (incluye secciones por equipo)
├── informe.pdf                # PDF compilado del informe completo
├── secciones/
│   ├── _plantilla_equipo.tex  # Plantilla base de referencia para cada equipo observado
│   ├── equipo_lpqz.tex        # Grupo observado: Equipo LPQZ (T1-T3: RPC, gRPC y RMI)
│   └── declaracion_ia.tex     # Sección final de declaración de uso de inteligencia artificial
├── hojas_campo/               # Fotografías/escaneos de las hojas de campo manuscritas
│   └── .gitkeep
└── caratula_sga/
    ├── sga_caratula.tex       # Fuente LaTeX de la carátula de 1 página para el SGA
    └── sga_caratula.pdf       # PDF de 1 página con carátula y URL en una sola línea
```

## Requisitos de compilación

- Distribución LaTeX con `pdflatex` (MiKTeX o TeX Live) o `latexmk`.
- Paquetes estándar empleados: `inputenc`, `fontenc`, `babel` (`spanish`), `lmodern`, `geometry`, `amsmath`, `booktabs`, `tabularx`, `array`, `enumitem`, `fancyhdr`, `hyperref`.

## Instrucciones de compilación

### 1. Compilar el informe principal (`informe.pdf`)

Ejecutar `pdflatex` dos veces desde la raíz del repositorio para resolver la tabla de contenidos y las referencias internas:

```bash
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
```

O con `latexmk`:

```bash
latexmk -pdf -interaction=nonstopmode informe.tex
```

### 2. Compilar la carátula para el SGA (`caratula_sga/sga_caratula.pdf`)

```bash
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=caratula_sga caratula_sga/sga_caratula.tex
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=caratula_sga caratula_sga/sga_caratula.tex
```

## Checklist de entrega (GA-EXP-02)

1. Adjuntar en `hojas_campo/` las fotografías o escaneos legibles de las hojas de campo manuscritas (una por equipo observado).
2. Completar las secciones restantes de los demás equipos observados (excluyendo al equipo propio `BCM -- T4`).
3. Verificar que `informe.pdf` compile sin errores desde cero y que `caratula_sga/sga_caratula.pdf` tenga exactamente **1 página** con la URL del repositorio en **una sola línea**.
4. Publicar todo antes de las **23:59** del día de la sesión y subir únicamente `caratula_sga/sga_caratula.pdf` al SGA.
