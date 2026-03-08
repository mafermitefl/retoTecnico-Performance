# EJERCICIO 1 – PRUEBA DE CARGA (LOGIN API)

## Herramienta y entorno
- **Herramienta:** Apache JMeter  
- **Versión:** 5.6.3  
- **Requisito:** Java **8 o superior**

---

## Descripción del escenario
Se implementó una **prueba de carga** sobre el endpoint de autenticación **`/auth/login`** de la API **fakestoreapi.com**, con el objetivo de evaluar el comportamiento del servicio ante **múltiples solicitudes concurrentes**.

---

## Ejecución del test (GUI)

1. **Descargar el proyecto desde GitHub**
   - Acceder al repositorio del ejercicio.
   - Hacer clic en **Code → Download ZIP**.
   - Descomprimir el archivo en el equipo local.

2. **Abrir Apache JMeter**
   - Acceder a la carpeta donde se descargó JMeter.
   - Ingresar a la carpeta **`bin`**.
   - Ejecutar:
     - `jmeter.bat` (Windows)
     - `jmeter.sh` (Linux/Mac)

   **Nota:**  
   Apache JMeter puede descargarse desde el sitio oficial:  
   👉 https://jmeter.apache.org/download_jmeter.cgi

3. **Abrir el plan de pruebas**
   - En JMeter seleccionar **File → Open**.
   - Abrir el archivo **`Ejercicio1.jmx`**.

4. **Verificar configuración del CSV**
   - Seleccionar **CSV Data Set Config**.
   - Verificar que el campo **`Filename`** apunte correctamente al archivo `.csv` incluido en el repositorio, ajustando la ruta según la ubicación local del proyecto.
   - Confirmar que **`Variable Names`** esté configurado como:
     ```
     user,passwd
     ```

5. **Ejecutar la prueba**
   - Presionar el botón **Start (▶)** para iniciar la ejecución.
   - En caso de ser necesario, detener la prueba utilizando el botón **Stop (■)**.

---

## Ejecución en modo no-GUI y generación de reporte HTML

### Consideraciones previas
Antes de ejecutar el script desde consola:

- Ejecutar el comando desde la carpeta **`bin`** de JMeter.
- Verificar que el archivo **`.jmx`** exista en la ruta indicada.
- Ajustar las rutas según el entorno local.
- La carpeta de salida del reporte **NO debe existir previamente** o debe estar vacía.

### Nota importante sobre la estructura de carpetas
Si se desea organizar los resultados utilizando una estructura de carpetas personalizada (por ejemplo, por fecha o por nivel de prueba, como `2025-12-29\100PTS`), es obligatorio **crear previamente dichas carpetas** antes de ejecutar el comando.

Si las carpetas indicadas en las rutas del archivo `.jtl` o del reporte HTML **no existen**, JMeter generará un error y la ejecución fallará.

El archivo de resultados (`.jtl`) se crea automáticamente, pero **las carpetas no**.

### Ejemplo genérico de ejecución (PowerShell – Windows)

```powershell
.\jmeter.bat -n `
-t "RUTA\AL\PROYECTO\Ejercicio1.jmx" `
-l "RUTA\DE\SALIDA\resultados.jtl" `
-e `
-o "RUTA\DE\SALIDA\Reporte"

Nota: Ejemplo de ejecución del script en PowerShell, en el archivo ScriptShell.txt