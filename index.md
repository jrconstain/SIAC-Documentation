# SIAC — Sistema Inteligente de Actualización de Contingencias (Carvajal S.A.)

**SIAC** es una aplicación de escritorio que asiste la **pre‑revisión** de reportes de contingencias jurídicas enviados por firmas de abogados, comparándolos contra un **archivo maestro** (Excel). La salida está pensada para **uso humano**: genera un Excel actualizado (solo para los abogados analizados) y un **log** que resume cambios y hallazgos.  

> ⚠️ Importante: SIAC **no reemplaza** la revisión profesional. Es un **asistente**. La decisión final y la actualización oficial del maestro deben ser realizadas y validadas por un/a abogado/a o responsable del proceso.

---

## 1) Qué hace SIAC

A partir de un **Excel maestro** y un **reporte (PDF)**, SIAC:

1. **Filtra el maestro** por uno o varios abogados seleccionados.
2. Envía al modelo de IA el **PDF + el subconjunto del maestro**.
3. Detecta y reporta:
   - **Actualizaciones** (cambios en *Calificación* y/o *Cuantía*).
   - **Nuevos procesos** (están en el reporte, no están en el maestro).
   - **Iguales** (sin cambios relevantes).
   - **Faltantes** (están en el maestro filtrado, pero no aparecen en el PDF).
4. Devuelve:
   - Un **Excel actualizado** (solo para el/los abogado(s) analizados).
   - Un **log** (resumen + totales + detalle por categoría).  

El backend construye el log en un formato legible y truncando listas largas cuando aplica.

---

## 2) Flujo de uso (paso a paso)

### 2.1 Pantalla de carga
1. Abre la aplicación **SIAC**.
2. Carga el **Archivo Maestro (.xlsx)**.
3. Carga el **Reporte de Abogados (.PDF**).
4. Selecciona **uno o varios abogados** en el desplegable.
5. Presiona **Analizar**.

El front:
- Lee la primera hoja del Excel, busca la columna **"Abogado"**, y construye la lista de abogados únicos para el desplegable. 
- No permite analizar si falta algún archivo o si no se selecciona al menos un abogado.

### 2.2 Durante el análisis
Aparece un estado “**Analizando Documentos…**”. La aplicación no muestra barra de progreso.  
El tiempo depende de:
- Tamaño del PDF.
- Número de procesos del/los abogado(s) seleccionados.
- Latencia y carga del servicio de IA.

### 2.3 Resultados
Al finalizar, SIAC muestra:
- Botón para **descargar el Excel actualizado**.
- Vista previa del **Log de Cambios**.
- Botón para descargar el log en **.txt** (si está habilitado en el front).

---

## 3) Requisitos de entrada

### 3.1 Excel Maestro (.xlsx)
Debe contener, como mínimo:
- `Abogado`
- `Radicado`
- `Calificación contingencia`
- `Cuantía contingencia (m/l)`

El backend valida que exista la columna **Abogado** antes de procesar.

> Recomendación: Mantener nombres de columnas consistentes y sin variaciones ortográficas (mayúsculas/minúsculas no suelen afectar en el front, pero sí en otros pasos del pipeline).

### 3.2 Reporte de abogados (idealmente PDF)
El backend envía el archivo como `application/pdf` al modelo. 
Por ello, aunque el front acepte `.doc/.docx/.xlsx` además de `.pdf`, el uso recomendado para el pipeline actual es **PDF**. 

---

## 4) Qué entrega SIAC

### 4.1 Excel actualizado (subconjunto por abogado)
El backend:
- Aplica cambios del modelo sobre el maestro filtrado usando `Radicado` como llave.   
- Genera columnas de auditoría para campos clave:
  - `Calificación contingencia [Original]`
  - `Calificación contingencia [Actualizada]`
  - `Cuantía contingencia (m/l) [Original]`
  - `Cuantía contingencia (m/l) [Actualizada]`

Adicionalmente, el modelo tiende a devolver columnas de control como:
- `updated` (p.ej., `igual`, `actualizado`, `nuevo`)
- `tipo_actualización` (p.ej., `cambio calificación`, `aumento cuantía`) 

### 4.2 Log de cambios
El modelo debe devolver un JSON con:
- `log` (resumen + totales + detalles)
- `updatedExcelData` (CSV como string)  

El backend transforma el log a un formato “Markdown simple” para el front.

---

## 5) Reglas de comparación (lógica de negocio)

Estas reglas viven en el prompt del sistema que se envía al modelo (Gemini).

### 5.1 Emparejamiento por Radicado
- Se compara por el campo **`Radicado`**.
- Se toleran diferencias de formato: por ejemplo radicado abreviado vs. completo.
- En caso de equivalencia, se conserva el radicado del maestro como referencia principal. 

### 5.2 Calificación de contingencia
- Se trabaja con la **macrocategoría** (p.ej., `REMOTO`, `POSIBLE`, `PROBABLE`, etc.).
- Textos como “40% POSIBLE” se interpretan como **POSIBLE** (sin cambio). 

### 5.3 Cuantía
- Regla crítica: **no inferir ni recalcular**.
- Si el documento tiene una frase con valores + costos/instancias, se copia **literalmente** como texto.
- Si hay un valor único claro, se puede normalizar.
- En caso de duda, se conserva el texto literal.

### 5.4 Nuevos y faltantes
- **Nuevo**: aparece en el PDF pero no en el maestro → se agrega.
- **Faltante**: aparece en el maestro (filtrado) pero no en el PDF → se lista en el log, pero **no se elimina** del maestro. 

---

## 6) Recomendaciones operativas (para el equipo usuario)

1. **Siempre revise el Excel de salida** antes de actualizar el maestro oficial.
2. Use SIAC como:
   - detector de cambios,
   - checklist,
   - y generador de “candidatos” a actualización.
3. Cuando el PDF tenga:
   - radicados incompletos,
   - tablas mal estructuradas,
   - escaneos de baja calidad,
   - o procesos sin radicado,
   espere más ambigüedad y **más revisión humana**.
4. Ante inconsistencias, valide con:
   - el reporte original,
   - el histórico del maestro,
   - y/o la firma de abogados.

> Filosofía del sistema: **“diseñado para humanos, no para automatización total”**. El output facilita el trabajo, pero la validación y actualización final deben ser humanas.

---

## 7) Arquitectura técnica (para IT / deployment)

### 7.1 Componentes
- **Frontend**: React + TypeScript.
  - Carga archivos, extrae lista de abogados desde el Excel con `xlsx`, permite selección múltiple. 
- **Backend**: FastAPI (Uvicorn).
  - Endpoint principal: `POST /siac/process` recibe:
    - `master_file` (Excel)
    - `pdf_file` (PDF)
    - `abogados` (lista en form-data)
  - Entrega JSON con:
    - log en texto
    - archivo .xlsx en base64
    - nombre sugerido del archivo 
- **Servicio LLM**: integración con Google Gemini vía `google.genai`.
  - Usa `GEMINI_API_KEY` y `MODEL_ID` desde `.env`. 
  - Envía `PDF bytes + JSON del maestro filtrado` y recibe texto con el JSON de salida. 

### 7.2 Servir el frontend desde el backend
El backend monta un directorio `static/` como raíz (`/`) para servir el frontend compilado:

> Implicación: el **deployment** típico es un paquete con:
> - `SIAC.exe`
> - carpeta `static/` (build del front)
> - archivo `.env`

### 7.3 Ubicación de archivos en modo PyInstaller
La app usa `app_base_dir()` para resolver rutas:
- En desarrollo: carpeta del proyecto.
- En ejecutable: carpeta donde está el `.exe`.

Esto se usa para ubicar `.env` y `static/`. 

---

## 8) Configuración (.env)

En la misma carpeta del ejecutable debe existir un archivo `.env` con:

```bash
GEMINI_API_KEY="TU_API_KEY"
MODEL_ID="gemini-1.5-pro"
```

- `MODEL_ID` tiene valor por defecto `gemini-1.5-pro` si no se especifica. 

> Buenas prácticas IT:
> - Mantener el `.env` restringido (permisos del sistema de archivos).
> - Rotar la API key según política interna.
> - Evitar compartir `.env` por correo o canales no autorizados.

---

## 9) Build y empaquetado (para IT)

### 9.1 Dependencias backend (Python)
Recomendado usar un `venv`:

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
pip install -r requirements.txt
```

Dependencias principales (orientativas):
- fastapi, uvicorn
- pandas, openpyxl
- pydantic-settings
- google-genai (SDK)
- python-multipart (para form uploads)

### 9.2 Compilar frontend
En el proyecto del front:

```bash
npm install
npm run build
```

Copiar el build resultante dentro del backend como:

```
backend/static/
  index.html
  assets/...
```

### 9.3 Ejecutar en desarrollo (sin empaquetar)
```bash
python main.py
```

El backend puede abrir el navegador automáticamente en:
- `http://127.0.0.1:8000`

### 9.4 PyInstaller (recomendación de empaquetado)
Dado que el backend espera encontrar `static/` y `.env` junto al ejecutable (carpeta del `.exe`), lo más robusto suele ser `--onedir`:

```bash
pyinstaller --noconfirm --clean --onedir ^
  --name SIAC ^
  main.py
```

Luego:
- Copiar `static/` a `dist/SIAC/static/`
- Copiar `.env` a `dist/SIAC/.env`

> Nota: Si se usa `--onefile`, se recomienda igualmente distribuir `static/` y `.env` al lado del `.exe`, porque el código resuelve rutas desde el directorio del ejecutable (no desde `_MEIPASS`). 

---

## 10) Consideraciones de seguridad y red

- **CORS** está configurado como `allow_origins=["*"]` en el backend (útil en pruebas, no ideal en producción). 
  - Para deployment interno, se recomienda restringirlo a orígenes específicos.
- La app procesa:
  - Excel maestro (puede contener datos sensibles).
  - Reportes legales (datos sensibles).
  - Transmite el PDF y el subset del maestro al proveedor del modelo de IA.

**Recomendación**: validar con el área legal/seguridad:
- qué datos pueden salir del perímetro,
- políticas de retención,
- y medidas de anonimización si aplican.

---

## 11) Limitaciones conocidas

1. **No es un sistema 100% determinista**: la interpretación depende de un modelo de IA.
2. **Calidad del PDF** impacta directamente el resultado.
3. **Radicados incompletos o inconsistentes** pueden generar:
   - falsos positivos de “nuevo”,
   - o dificultades de emparejamiento.
4. El sistema está diseñado como **asistente de pre‑revisión**, no como robot de actualización automática del maestro.

---

## 12) Troubleshooting rápido

### “No viene la columna abogado…”
- El front requiere una columna llamada exactamente `Abogado` en la primera hoja. 
Solución: revisar encabezados del Excel y volver a exportar.

### “Los abogados no existen en el maestro…”
- El backend valida que los abogados seleccionados existan en el master. 
Solución: revisar espacios, tildes, variantes del nombre; preferible normalizar nombres en el maestro.

### Error “La respuesta del modelo no es JSON válido”
- Ocurre si el modelo devuelve texto extra o un JSON incompleto. El backend intenta limpiar fences y recortar el JSON automáticamente, pero puede fallar. 
Solución: reintentar; si persiste, revisar logs del backend.

### “Error al procesar con el modelo de IA”
- Verificar:
  - Conectividad a internet.
  - API key válida en `.env`. 
  - Cuotas y permisos del proveedor.

---

## 13) Uso responsable (obligatorio)

SIAC puede cometer errores de interpretación. Por ello:

- **Nunca** actualice el maestro oficial sin revisión humana.
- Use el Excel de salida como **propuesta** o “borrador de actualización”.
- Mantenga trazabilidad (quién ejecutó, cuándo, qué archivo se usó, y decisión final).

---

## 14) Contacto / Soporte
Para soporte técnico, contactar al equipo de IT de Carvajal y/o al desarrollador responsable del proyecto SIAC.
