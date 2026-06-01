# FakeStoreAPI - Prueba de Carga con JMeter CLI

![JMeter](https://img.shields.io/badge/JMeter-5.6.3-D22128?logo=apachejmeter)
![Java](https://img.shields.io/badge/Java-21.0.10-007396?logo=openjdk)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1+-5391FE?logo=powershell)
![License](https://img.shields.io/badge/License-MIT-green)

> Prueba de carga automatizada del endpoint `/auth/login` de FakeStoreAPI, ejecutada en modo CLI con JMeter 5.6.3, parametrización CSV y reporte HTML con gráficos.

---

## 🎯 Objetivo del Proyecto

Realizar una prueba de carga del servicio de login de FakeStoreAPI que cumpla con los siguientes criterios de aceptación:

| Criterio | Valor Esperado |
|----------|---------------|
| 🎯 Throughput objetivo | ≥ 20 TPS sostenidos |
| ⏱️ Tiempo de respuesta máximo | ≤ 1.5 segundos por petición |
| ❌ Tasa de error aceptable | < 3% del total de peticiones |
| ✅ Validación funcional | HTTP 201 + campo `token` presente en JSON |

---

## ✅ Escenarios Validados

| ID | Escenario | Estado | Observaciones |
|----|-----------|--------|--------------|
| LC-01 | Login con credenciales válidas (5 usuarios CSV) | ✅ Completado | Todos retornan token JWT |
| LC-02 | Carga sostenida de 20 TPS durante 60 segundos | ⚠️ Parcial | 18.37 TPS promedio (limitación externa) |
| LC-03 | Validación de tiempo de respuesta ≤ 1.5s | ⚠️ Parcial | 18 muestras excedieron el límite (1.5%) |
| LC-04 | Tasa de error < 3% | ✅ Completado | 1.50% de errores (todos por Duration Assertion) |
| LC-05 | Generación de reporte HTML con gráficos | ✅ Completado | Dashboard generado vía `-e -o` |

---

## 🏗️ Arquitectura y Estructura de Carpetas

```
fakestoreapi-exercise3-jemter/
├── test_plan.jmx              # Plan de prueba JMeter (configurado para CLI)
├── credentials.csv            # Datos parametrizados: username,password
├── validation_questions.md    # Preguntas exploratorias + respuestas documentadas
├── conclusiones.txt           # Hallazgos, métricas y conclusiones del ejercicio
├── readme.txt                 # Instrucciones paso a paso + versiones tecnológicas
├── results.jtl                # [GENERADO] Resultados crudos de la ejecución
├── jmeter.log                 # [GENERADO] Log de ejecución para debugging
└── report/                    # [GENERADO] Dashboard HTML con gráficos
    ├── index.html             # 📊 Reporte principal interactivo
    ├── statistics.json        # Métricas consolidadas en JSON
    └── content/               # Assets del dashboard (JS, CSS, imágenes)
```

### Componentes Clave del Test Plan

| Componente | Propósito | Configuración Relevante |
|------------|-----------|------------------------|
| **CSV Data Set Config** | Parametrización de credenciales | `filename=credentials.csv`, `variables=username,password`, `recycle=true` |
| **Thread Group** | Control de concurrencia | 15 threads, ramp-up 5s, duración 65s |
| **Constant Throughput Timer** | Control de TPS objetivo | `1200.0 samples/min` (20 TPS × 60s) |
| **HTTP Request** | Solicitud POST al endpoint | `POST https://fakestoreapi.com/auth/login`, body JSON dinámico |
| **Header Manager** | Headers de la petición | `Content-Type: application/json`, `Accept: application/json` |
| **Duration Assertion** | Validación de tiempo de respuesta | Máximo 1500 ms |
| **Response Assertion** | Validación de código HTTP | Espera `201` (comportamiento real del servicio) |
| **JSR223 Assertion (Groovy)** | Validación de presencia de token | Parseo JSON + verificación campo `token` |

---

## 📊 Estrategia de Datos y Validación por Contrato

### Archivo CSV de Entrada (`credentials.csv`)

```csv
username,password
donero,ewedon
kevinryan,kev02937@
johnd,m38rmF$
derek,jklg*_56
mor_2314,83r5^_
```

### Contrato de Respuesta Esperado

```json
// ✅ Respuesta exitosa (HTTP 201)
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}

// ❌ Respuesta de error (HTTP 401)
// Body: texto plano, no JSON
"username or password is incorrect"
```

### Hallazgos de Exploración Previa

| Pregunta | Respuesta | Evidencia |
|----------|-----------|-----------|
| ¿Qué código HTTP devuelve login exitoso? | **201 Created** (no 200) | `curl -v` + análisis de headers |
| ¿El token es un JWT válido? | ✅ Sí, decodificable | Payload: `{sub, user, iat}` (sin `exp`) |
| ¿Existe rate-limiting visible? | ❌ No hay headers `X-RateLimit-*` | Inspección de respuestas bajo carga |
| ¿Qué pasa con credenciales inválidas? | HTTP 401 + body en texto plano | Pruebas manuales con `curl` |
| ¿Puedo reusar las mismas credenciales? | ✅ Sí, sin bloqueo observado | 10 logins consecutivos del mismo usuario |

> ⚠️ **Nota crítica**: El requisito original indicaba validar HTTP 200, pero el servicio real retorna **HTTP 201**. El test plan fue alineado al comportamiento observado para evitar falsos negativos.

---

## ⚙️ Configuración Técnica

### Variables del Test Plan (`test_plan.jmx`)

```properties
# Configuración centralizada en User Defined Variables
target_tpm=1200.0          # 20 TPS × 60 segundos
duration_seconds=65        # Duración total de la prueba (incluye ramp-up)
```

### Propiedades de JMeter Aplicadas

```properties
# Desde user.properties o línea de comandos
jmeter.save.saveservice.output_format=csv
jmeter.save.saveservice.timestamp_format=ms
jmeter.save.saveservice.response_data.on_error=true
jmeter.reportgenerator.outputdir=./report
```

---

## 🚀 Ejecución del Framework

### Requisitos Previos

- ✅ Java 21.0.10 
- ✅ JMeter 5.6.3 accesible desde terminal
- ✅ PowerShell 5.1+ (Windows)
- ✅ Disponibilidad de `https://fakestoreapi.com`

### Comandos de Ejecución (PowerShell)

```powershell
# 1. Navegar a la carpeta del proyecto
Set-Location C:\DEV\fakestoreapi-exercise3-jemter

# 2. (Opcional) Eliminar reporte anterior si existe
if (Test-Path .\report) { Remove-Item .\report -Recurse -Force }

# 3. Ejecutar prueba en modo CLI con generación de reporte
jmeter -n -t test_plan.jmx -l results.jtl -j jmeter.log -e -o .\report

# 4. Abrir dashboard en navegador
Start-Process .\report\index.html
```

### Ubicación de Artefactos Generados

```
fakestoreapi-exercise3-jemter/
├── report/
│   ├── index.html              # 📊 Dashboard principal (abrir en navegador)
│   ├── statistics.json         # Métricas consolidadas para análisis programático
│   ├── content/                # Assets del reporte (JS, CSS, gráficos)
│   └── pages/                  # Vistas secundarias del dashboard
├── results.jtl                 # 📄 Resultados crudos en formato CSV
└── jmeter.log                  # 🔍 Log detallado de ejecución para debugging
```

---

## 🧪 Resultados Obtenidos y Contrato Descubierto

### Métricas Consolidadas de la Ejecución

| Métrica | Valor Obtenido | Criterio | Estado |
|---------|---------------|----------|--------|
| 📈 Throughput promedio | **18.37 TPS** | ≥ 20 TPS | ⚠️ No cumplido |
| 🎯 Mejor intervalo estable | **19.9 TPS** | ≥ 20 TPS | ⚠️ Cercano |
| ⏱️ Tiempo medio de respuesta | **399.80 ms** | ≤ 1500 ms | ✅ Cumplido |
| 📊 Percentil 90 | **381 ms** | ≤ 1500 ms | ✅ Cumplido |
| 📉 Tasa de error | **1.50%** | < 3% | ✅ Cumplido |
| 🔁 Muestras totales | **1,201** | - | ℹ️ Informativo |
| ✅ Muestras exitosas | **1,183** | - | ℹ️ Informativo |
| ❌ Muestras fallidas | **18** | - | ℹ️ Informativo |

### Análisis de Fallos

| Tipo de Fallo | Cantidad | Causa Raíz | Impacto |
|--------------|----------|-----------|---------|
| Duration Assertion | 18 | Latencia > 1.5s en picos de carga | Falso negativo funcional (el login sí se completó) |
| HTTP Error (4xx/5xx) | 0 | - | ✅ Sin errores de protocolo |
| Timeout de conexión | 0 | - | ✅ Conectividad estable |

> 📌 **Conclusión clave**: Los 18 fallos fueron exclusivamente por superar el umbral de 1.5 segundos, **no por fallos de autenticación**. El servicio respondió correctamente en todos los casos.

---

## 🔍 Buenas Prácticas Implementadas

| Categoría | Práctica | Beneficio |
|-----------|----------|-----------|
| 🧭 Exploración | Validación previa con `curl` + documentación en `validation_questions.md` | Evita suposiciones incorrectas sobre el contrato del servicio |
| 📦 Parametrización | CSV Data Set con reciclado de usuarios | Reutilización de datos sin hardcodeo en el JMX |
| 🎯 Control de Carga | Constant Throughput Timer + cálculo de threads | Aproximación controlada al objetivo de 20 TPS |
| ✅ Validación Multi-nivel | Duration + Status Code + JSON Assertion | Cobertura funcional y no-funcional en una sola prueba |
| 📊 Reporting | Generación HTML vía CLI (`-e -o`) | Evidencia visual lista para revisión sin herramientas adicionales |
| 🔧 Configuración Externa | Variables en User Defined Variables | Facilita ajustes sin modificar la estructura del test plan |
| 📝 Documentación | `readme.txt` + `conclusiones.txt` + `validation_questions.md` | Reproducibilidad total y trazabilidad de decisiones técnicas |

---

## 📈 Métricas de Calidad del Ejercicio

### Cobertura Funcional
- ✅ Flujo de login: 100% automatizado con 5 credenciales válidas
- ✅ Validaciones por capa: HTTP (201), JSON (token), Performance (≤1.5s)
- ✅ Casos data-driven: 5 usuarios parametrizados desde CSV

### Estabilidad y Confiabilidad
- 🔁 Reintentos: No aplicable (servicio externo sin control)
- ⏱️ Timeouts: Configurados vía `--max-time 60` en exploración y JMeter
- 🧪 Aislamiento: Cada thread usa credenciales independientes del CSV

### Mantenibilidad
- 📐 Separación de responsabilidades: CSV (datos), JMX (lógica), MD/TXT (documentación)
- 🔍 Logs estructurados: `jmeter.log` + `results.jtl` para análisis posterior
- ⚙️ Configuración externa: Variables en UDV para ajustes sin recompilar

### Portabilidad
- 💻 Ejecución CLI: Compatible con Windows (PowerShell), Linux y macOS
- 🔄 Reproducibilidad: `readme.txt` permite ejecutar el ejercicio en cualquier entorno con las versiones indicadas
- 📦 Entrega autocontenida: Carpeta completa con todos los insumos necesarios

---

## 🤝 Contribuciones y Mantenimiento

### ¿Cómo reproducir este ejercicio?

1. Clonar o descargar la carpeta `fakestoreapi-exercise3-jemter`
2. Verificar versiones:
   ```powershell
   java -version
   jmeter --version
   ```
3. Ejecutar el comando de prueba indicado en la sección ```🚀 Ejecución del Framework```
4. Revisar `report/index.html` y `conclusiones.txt` para validar resultados

### ¿Cómo adaptar a otro endpoint o servicio?

| Paso | Acción | Archivo a modificar |
|------|--------|---------------------|
| 1 | Actualizar URL y método HTTP | `test_plan.jmx` → HTTP Request |
| 2 | Ajustar cuerpo de la petición | `test_plan.jmx` → HTTP Request body |
| 3 | Modificar datos de entrada | `credentials.csv` (mantener formato) |
| 4 | Revisar assertions según nuevo contrato | `test_plan.jmx` → Assertions |
| 5 | Actualizar documentación | `readme.txt`, `conclusiones.txt` |

### ¿Cómo depurar o analizar resultados?

```powershell
# Ver las primeras 10 líneas de resultados crudos
Get-Content .\results.jtl -TotalCount 10

# Contar errores por tipo de fallo
Select-String -Path .\results.jtl -Pattern "false" | Measure-Object

# Extraer tiempos de respuesta > 1500ms
Import-Csv .\results.jtl | Where-Object { $_.elapsed -gt 1500 } | Select-Object timeStamp, elapsed, responseCode

# Abrir log de ejecución en tiempo real (PowerShell 7+)
Get-Content .\jmeter.log -Wait
```

---

## 📬 Contacto y Soporte

**Desarrollado por:** Harry Izquierdo  
**Perfil:** QA Automation Engineer | 12+ años en desarrollo | 4+ años en QA  
**Enfoque:** Calidad con visión de producto, automatización sostenible, comunicación efectiva  

> *"La automatización no es solo hacer que las pruebas corran; es crear confianza en cada release."*