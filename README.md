# Coevaluación de Exposiciones -- GA-EXP-02 (ISR-701 Aplicaciones Distribuidas)

Repositorio público para la entrega del informe individual de coevaluación de exposiciones correspondiente a la **Guía-Rúbrica GA-EXP-02** (SPA 2026-2027).

## Estructura del repositorio

```text
.
├── README.md                  # Instrucciones de compilación y estructura
├── .gitignore                 # Excluye archivos auxiliares de LaTeX (conserva los .pdf)
├── informe.tex                # Documento principal en LaTeX (incluye secciones por equipo)
├── informe.pdf                # PDF compilado del informe completo
├── secciones/
│   ├── _plantilla_equipo.tex  # Plantilla base de referencia
│   ├── t1_rpc.tex             # T1: RPC
│   ├── t2_grpc.tex            # T2: gRPC
│   ├── t3_rmi.tex             # T3: RMI
│   ├── t4_sockets_ws.tex      # T4: Sockets TCP/UDP y WebSockets
│   ├── t5_pubsub.tex          # T5: Pub/Sub MQTT y JMS
│   ├── t6_soap_rest.tex       # T6: Servicios y microservicios SOAP/REST
│   └── t7_paralela.tex        # T7: Computación paralela
├── hojas_campo/               # Fotografías/escaneos de las hojas de campo manuscritas
│   └── hoja_t#.jpg            # Una imagen legible por cada equipo evaluado
└── caratula_sga/
    ├── sga_caratula.tex       # Fuente LaTeX de la carátula de 1 página para el SGA
    └── sga_caratula.pdf       # PDF de 1 página con carátula y URL en una sola línea
```

## Requisitos de compilación

- Distribución LaTeX con `pdflatex` (TeX Live o MiKTeX) o `latexmk`.
- Paquetes estándar empleados: `inputenc`, `fontenc`, `babel` (español), `lmodern`, `geometry`, `amsmath`, `booktabs`, `tabularx`, `array`, `enumitem`, `fancyhdr`, `hyperref`.

## Instrucciones de compilación

### 1. Compilar el informe principal (`informe.pdf`)

Con `pdflatex` (ejecutar dos veces para generar correctamente la tabla de contenidos y las referencias):

```bash
pdflatex -interaction=nonstopmode informe.tex
pdflatex -interaction=nonstopmode informe.tex
```

O con `latexmk`:

```bash
latexmk -pdf -interaction=nonstopmode informe.tex
```

### 2. Compilar la carátula para el SGA (`caratula_sga/sga_caratula.pdf`)

```bash
cd caratula_sga
pdflatex -interaction=nonstopmode sga_caratula.tex
```

## Flujo de trabajo recomendado (Checklist GA-EXP-02)

1. **Durante la sesión:** llenar a mano una hoja de campo por cada equipo observado (sin grabar, sin interrumpir, sin acordar notas ni usar IA).
2. **Al finalizar:** tomar foto legible a cada hoja y guardarla en `hojas_campo/` (por ejemplo, `hoja_t1.jpg`, `hoja_t2.jpg`, etc.).
3. **Configurar `informe.tex`:**
   - Completar los datos de portada (nombre, equipo propio, fecha, URL pública).
   - Comentar con `%` la línea `\input{secciones/tX_...}` correspondiente a **tu propio equipo**.
4. **Completar cada sección en `secciones/`:**
   - Identificación completa (equipo, tema, fecha, hora de inicio y fin).
   - Niveles `0--4` y **evidencia observable** en todas las dimensiones (`D1`--`D6`): número de diapositiva, minuto, conceptos, errores técnicos, salida de demo, pregunta y respuesta.
   - Fórmula, pesos y cuenta aritmética escrita para la **nota sugerida**:
     $$\text{Nota} = \frac{10\cdot D_1 + 20\cdot D_2 + 15\cdot D_3 + 20\cdot D_4 + 25\cdot D_5 + 10\cdot D_6}{4} \times 0.1$$
   - Una **fortaleza** y una **mejora** específicas y accionables.
5. **Compilar y verificar:** compilar `informe.tex` y `caratula_sga/sga_caratula.tex` comprobando que no haya errores y que `sga_caratula.pdf` tenga exactamente **1 página** con la URL pública del repositorio en **una sola línea**.
6. **Publicar antes de las 23:59 del día de la sesión:** hacer `push` al repositorio **público** (incluyendo `.tex`, `README.md`, `informe.pdf` y `hojas_campo/`) y subir únicamente `caratula_sga/sga_caratula.pdf` en el SGA.
