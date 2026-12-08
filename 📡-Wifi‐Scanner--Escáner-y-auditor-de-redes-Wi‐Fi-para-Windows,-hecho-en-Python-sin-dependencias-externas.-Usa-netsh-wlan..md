<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📡 Wifi-Scanner</h1>
<p>Escáner y auditor de redes Wi-Fi para <strong>Windows</strong>, hecho en Python sin dependencias externas. Usa <code>netsh wlan</code>.</p>
<h2>Qué hace</h2>
<ul>
<li>Lista cada punto de acceso (BSSID) con señal, canal, banda y seguridad</li>
<li>Recomienda canales según la interferencia</li>
<li>Audita la seguridad: redes abiertas, WEP/WPA y posibles <em>evil twin</em></li>
<li>Monitorea cambios en forma continua</li>
<li>Guarda historial, compara escaneos y muestra tendencias de señal</li>
<li>Exporta a JSON, CSV y reporte HTML</li>
</ul>
<h2>Inicio rápido</h2>
<pre><code class="language-bash">git clone https://github.com/LuisGabrielMelo/Wifi-scanner.git
cd Wifi-scanner
python wifi_scanner.py
</code></pre>
<h2>Uso responsable</h2>
<p>El escaneo es <strong>pasivo</strong>: muestra lo mismo que ve el selector Wi-Fi de Windows. No captura tráfico, no inyecta paquetes y no lee contraseñas.</p>
<hr>
<h2>Primeros pasos</h2>
<h3>Requisitos</h3>
<ul>
<li>Windows 10 u 11</li>
<li>Python 3.9 o superior</li>
<li>Wi-Fi activado</li>
</ul>
<p>No hace falta <code>pip install</code>.</p>
<h3>Primer escaneo</h3>
<pre><code class="language-bash">python wifi_scanner.py
</code></pre>
<h3>Cómo leer la tabla</h3>

Columna | Significado
-- | --
SSID | Nombre de la red. [Red Oculta] si no lo anuncia
Señal | Porcentaje informado por Windows
Calidad | Excelente (80 % o más), Buena (60-79), Regular (40-59), Débil (menos de 40)
Canal / Banda | Canal y 2.4, 5 o 6 GHz
Seguridad | WPA3, WPA2, WPA, WEP, OWE, Abierta o Desconocida


<hr>
<h2>Exportar datos</h2>
<pre><code class="language-bash">python wifi_scanner.py --exportar-json redes.json
python wifi_scanner.py --exportar-csv redes.csv
python wifi_scanner.py --exportar-html reporte.html --fabricante
</code></pre>
<p>Las exportaciones respetan los filtros.</p>
<ul>
<li><strong>CSV:</strong> para Excel en español usá <code>--csv-sep ";"</code>.</li>
<li><strong>HTML:</strong> un solo archivo, sin recursos externos, con la auditoría incluida.</li>
</ul>
<h3>JSON por consola</h3>
<pre><code class="language-bash">python wifi_scanner.py --json
python wifi_scanner.py --json --auditoria
</code></pre>
<p>El segundo devuelve un objeto con <code>redes</code> y <code>hallazgos</code>. Los mensajes de registro van por stderr.</p>
<blockquote>
<p>Los archivos exportados incluyen nombres y MAC de redes cercanas. Revisalos antes de compartirlos o subirlos al repositorio.</p>
</blockquote>
<hr>
<h2>Problemas frecuentes</h2>
<p><strong>No se detectan redes.</strong> Verificá que el Wi-Fi esté activado y que el servicio <em>Configuración automática de WLAN</em> esté corriendo. En Windows 11 puede ser necesario activar los Servicios de ubicación.</p>
<p><strong>"Este escáner requiere Windows".</strong> El escaneo usa <code>netsh</code>. En otros sistemas solo funcionan <code>--historial</code>, <code>--tendencia</code>, <code>--comparar</code> y <code>--actualizar-oui</code>.</p>
<p><strong>No aparece el fabricante.</strong> Ejecutá primero <code>python wifi_scanner.py --actualizar-oui</code>.</p>
<p><strong>Se ven códigos raros en vez de colores.</strong> Usá <code>--sin-color</code>.</p>
<p><strong>No se puede escribir el CSV.</strong> Cerralo en Excel y volvé a exportar.</p>
<p><strong>Windows en otro idioma.</strong> El programa reconoce la salida de <code>netsh</code> en español e inglés.</p>
<p>Si el problema sigue, abrí un <a href="https://github.com/LuisGabrielMelo/Wifi-scanner/issues">issue</a> con la salida de <code>-v</code>, ocultando nombres y MAC de redes.</p></body></html><!--EndFragment-->
</body>
</html># 📡 Wifi-Scanner

Escáner y auditor de redes Wi-Fi para **Windows**, hecho en Python sin dependencias externas. Usa `netsh wlan`.

## Qué hace

- Lista cada punto de acceso (BSSID) con señal, canal, banda y seguridad
- Recomienda canales según la interferencia
- Audita la seguridad: redes abiertas, WEP/WPA y posibles *evil twin*
- Monitorea cambios en forma continua
- Guarda historial, compara escaneos y muestra tendencias de señal
- Exporta a JSON, CSV y reporte HTML

## Inicio rápido

```bash
git clone https://github.com/LuisGabrielMelo/Wifi-scanner.git
cd Wifi-scanner
python wifi_scanner.py
```

## Uso responsable

El escaneo es **pasivo**: muestra lo mismo que ve el selector Wi-Fi de Windows. No captura tráfico, no inyecta paquetes y no lee contraseñas.

---

## Primeros pasos

### Requisitos

- Windows 10 u 11
- Python 3.9 o superior
- Wi-Fi activado

No hace falta `pip install`.

### Primer escaneo

```bash
python wifi_scanner.py
```

### Cómo leer la tabla

| Columna | Significado |
|---|---|
| SSID | Nombre de la red. `[Red Oculta]` si no lo anuncia |
| Señal | Porcentaje informado por Windows |
| Calidad | Excelente (80 % o más), Buena (60-79), Regular (40-59), Débil (menos de 40) |
| Canal / Banda | Canal y 2.4, 5 o 6 GHz |
| Seguridad | WPA3, WPA2, WPA, WEP, OWE, Abierta o Desconocida |

`★` marca la red a la que estás conectado. Un mismo SSID puede aparecer varias veces, una por cada punto de acceso.

### Archivos que genera

En la carpeta `.wifi_scanner` de tu usuario:

- `historial.jsonl`: escaneos guardados (conserva alrededor de los últimos 500)
- `oui.csv`: base de fabricantes, solo si la descargás

---

## Comandos

`python wifi_scanner.py --help` muestra la ayuda completa.

### Filtros y columnas

| Opción | Descripción |
|---|---|
| `--filtrar-ssid TEXTO` | Filtra por nombre (coincidencia parcial) |
| `--solo-seguras` | Solo WPA2, WPA3 y OWE |
| `--banda 2.4\|5\|6` | Solo una banda |
| `--min-senal N` | Señal mínima (0-100) |
| `--ordenar senal\|ssid\|canal` | Orden (por defecto: `senal`) |
| `--bssid` | Muestra la MAC del punto de acceso |
| `--fabricante` | Muestra el fabricante |
| `--distancia` | Distancia estimada (solo orientativa) |

```bash
python wifi_scanner.py --banda 5 --min-senal 50 --ordenar canal
```

### Canales

```bash
python wifi_scanner.py --canales
```

Analiza todas las redes, ignorando los filtros. En 2.4 GHz recomienda entre 1, 6 y 11; en 5 GHz entre canales sin DFS. Tu propia red también cuenta como ocupación. No se muestra si usás `--json`.

### Conexión y perfiles

```bash
python wifi_scanner.py --conexion
python wifi_scanner.py --redes-guardadas
```

### Fabricantes

Descargá una vez la base OUI de la IEEE (requiere internet):

```bash
python wifi_scanner.py --actualizar-oui
python wifi_scanner.py --fabricante --bssid
```

Las MAC virtuales o aleatorias no identifican fabricante. Con `--archivo-oui RUTA` podés guardar la base en otro lugar.

### Salida

| Opción | Descripción |
|---|---|
| `--sin-color` | Sin colores ANSI |
| `-v`, `--verbose` | Mensajes de depuración |
| `--version` | Versión del programa |

---

## Auditoría de seguridad

```bash
python wifi_scanner.py --auditoria
```

Revisa todas las redes visibles, sin conectarse a ninguna.

| Severidad | Hallazgo |
|---|---|
| 🔴 Alta | Estás conectado a una red abierta, WEP o WPA |
| 🔴 Alta | Redes con WEP |
| 🔴 Alta | Mismo SSID con seguridad mixta que incluye abierta, WEP o WPA (posible *evil twin*) |
| 🔴 Alta | Punto de acceso desconocido usando un SSID de tu línea base |
| 🟠 Media | Redes con WPA v1 o abiertas |
| 🟡 Baja | Canal con 5 o más puntos de acceso, o seguridad mixta moderna (ej. WPA2/WPA3) |
| ℹ️ Info | SSID ocultos |

Los hallazgos son indicios para revisar, no pruebas de un ataque.

### Línea base

Guarda los puntos de acceso que sabés que son tuyos:

```bash
python wifi_scanner.py --filtrar-ssid MiRed --guardar-linea-base confiables.json
python wifi_scanner.py --auditoria --linea-base confiables.json
```

Revisá el archivo después de crearlo: el filtro es parcial y todo lo visible que coincida queda marcado como confiable. Un repetidor nuevo tuyo aparecerá como desconocido hasta que actualices la línea base.

### Códigos de salida

Para usar en scripts:

| Código | Significado |
|---|---|
| 0 | Sin hallazgos altos |
| 1 | Error o no se detectaron redes |
| 2 | Hay hallazgos altos (también si los argumentos son inválidos) |

---

## Monitor e historial

### Monitor continuo

```bash
python wifi_scanner.py --monitor --intervalo 15 --alertar --log-eventos eventos.jsonl
```

Muestra redes nuevas, perdidas, cambios de nombre, canal o seguridad, y variaciones de señal de 10 puntos o más. Se detiene con `Ctrl+C`.

| Opción | Descripción |
|---|---|
| `--intervalo SEG` | Segundos entre escaneos (por defecto: 10) |
| `--ciclos N` | Cantidad de escaneos (0 = sin límite) |
| `--alertar` | Sonido ante redes nuevas, modificadas o hallazgos altos |
| `--log-eventos ARCHIVO` | Registra eventos en JSON Lines |

Sumá `--auditoria` para ver los hallazgos altos en vivo. `--monitor` no se puede combinar con `--json`.

### Historial

Cada escaneo se guarda automáticamente.

```bash
python wifi_scanner.py --historial          # lista los últimos escaneos
python wifi_scanner.py --comparar           # compara los dos últimos
python wifi_scanner.py --comparar 12 15     # compara dos específicos
python wifi_scanner.py --tendencia MiRed    # gráfico de señal (SSID o BSSID)
```

| Opción | Descripción |
|---|---|
| `--ultimos N` | Escaneos usados por `--tendencia` (por defecto: 40) |
| `--sin-historial` | No guarda este escaneo |
| `--archivo-historial RUTA` | Usa otro archivo de historial |

---

## Exportar datos

```bash
python wifi_scanner.py --exportar-json redes.json
python wifi_scanner.py --exportar-csv redes.csv
python wifi_scanner.py --exportar-html reporte.html --fabricante
```

Las exportaciones respetan los filtros.

- **CSV:** para Excel en español usá `--csv-sep ";"`.
- **HTML:** un solo archivo, sin recursos externos, con la auditoría incluida.

### JSON por consola

```bash
python wifi_scanner.py --json
python wifi_scanner.py --json --auditoria
```

El segundo devuelve un objeto con `redes` y `hallazgos`. Los mensajes de registro van por stderr.

> Los archivos exportados incluyen nombres y MAC de redes cercanas. Revisalos antes de compartirlos o subirlos al repositorio.

---

## Problemas frecuentes

**No se detectan redes.** Verificá que el Wi-Fi esté activado y que el servicio *Configuración automática de WLAN* esté corriendo. En Windows 11 puede ser necesario activar los Servicios de ubicación.

**"Este escáner requiere Windows".** El escaneo usa `netsh`. En otros sistemas solo funcionan `--historial`, `--tendencia`, `--comparar` y `--actualizar-oui`.

**No aparece el fabricante.** Ejecutá primero `python wifi_scanner.py --actualizar-oui`.

**Se ven códigos raros en vez de colores.** Usá `--sin-color`.

**No se puede escribir el CSV.** Cerralo en Excel y volvé a exportar.

**Windows en otro idioma.** El programa reconoce la salida de `netsh` en español e inglés.

Si el problema sigue, abrí un [[issue](https://github.com/LuisGabrielMelo/Wifi-scanner/issues)](https://github.com/LuisGabrielMelo/Wifi-scanner/issues) con la salida de `-v`, ocultando nombres y MAC de redes.