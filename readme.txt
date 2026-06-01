=================================================================
FAKESTOREAPI JETER CLI - GUÍA DE EJECUCIÓN
=================================================================
Proyecto: Prueba de carga del servicio de login
Herramienta: Apache JMeter 5.6.3 (Modo CLI)
Autor: Harry Izquierdo | QA Automation Engineer
Fecha: 31/05/2026
=================================================================

REQUISITOS PREVIOS (Verificar antes de iniciar)
-----------------------------------------------------------------
[ ] Java JDK 21.0.10 instalado
• Verificar: java -version
• Debe mostrar: "21.0.10"
[ ] Apache JMeter 5.6.3 disponible en PATH
• Verificar: jmeter --version
• Si no está en PATH, ejecutar desde la carpeta bin/ del unzip
[ ] PowerShell 5.1+ (Windows)
• Se usa para comandos de limpieza, ejecución y validación

PASO A PASO: EJECUCIÓN COMPLETA
-----------------------------------------------------------------
------------------------------------------
PASO 1: Ubicarse en la raíz del proyecto
------------------------------------------
• Navegar a la carpeta: fakestoreapi-exercise3-jemter
• Abrir terminal en esta ubicación
----------------------------------------------
PASO 2: Ejecutar la prueba de carga en CLI
----------------------------------------------
Ejecutar:
jmeter -f -n -t test_plan.jmx -l results.jtl -j jmeter.log -e -o .\report

Qué esperar:
• Consola mostrará progreso en tiempo real con el summariser de JMeter
• Se generarán/actualizarán automáticamente: results.jtl, jmeter.log y carpeta report/
• La prueba dura ~65 segundos (5s ramp-up + 60s carga sostenida)
• Al finalizar, debe mostrar: "Generating Dashboard" y "Dashboard generated"
------------------------------
PASO 3: Revisar los resultados
------------------------------
Abrir en tu navegador:
.\report\index.html

Qué validar en el reporte:
* Throughput: ~19.29 TPS global (pico estable alcanzó 20.1 TPS)
* Tasa de error: 0.16% (cumple el criterio < 3%)
* Tiempo promedio: 364.48 ms (cumple ≤ 1.5s en >99.8% de casos)
* Validación funcional: Campo "token" presente en todas las respuestas 201


Notas técnicas y validación rápida
-----------------------------------------------------------------
• El flag `-f` fuerza la sobrescritura de resultados previos sin borrar manualmente
• Para análisis programático, abre: .\report\statistics.json
• El archivo results.jtl contiene todos los samples en formato CSV
• Si deseas limpiar manualmente antes de correr:
  Remove-Item .\report -Recurse -Force
  Remove-Item .\results.jtl -Force
=================================================================