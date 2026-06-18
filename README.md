# AgroData Mini - Analizador de datos semanales

Mini proyecto en Python para analizar informacion semanal de varias fincas.
Permite cargar el CSV, calcular resumenes, clasificar resultados, generar alertas y exportar un reporte en TXT.

## Que incluye
- Base de datos CSV con 416 registros.
- Script principal para analizar datos semanales.
- Menu interactivo en consola.
- Reporte exportable en `reports/reporte_agrodata.txt`.
- Grafico sencillo en terminal sin dependencias externas.

## Estructura del proyecto
```text
agrodata-mini/
|-- data/
|   `-- agrodata_semanal.csv
|-- docs/
|-- reports/
|   `-- .gitkeep
|-- src/
|   `-- agrodata_mini.py
`-- README.md
```

## Datos incluidos
La base contiene informacion semanal de 8 fincas durante 52 semanas.
Columnas principales:
- finca
- municipio
- semana
- fecha_inicio
- litros_leche
- kg_maiz
- kg_sorgo
- costo_alimento
- lluvia_mm
- temperatura_promedio
- animales_activos
- incidencia_sanitaria
- observacion

## Que hace el script
1. Carga el CSV.
2. Calcula resumen general.
3. Genera ranking de fincas.
4. Busca una finca especifica.
5. Muestra las mejores semanas por produccion.
6. Genera alertas por baja produccion, lluvia alta o seguimiento sanitario.
7. Exporta un reporte `.txt`.
8. Muestra un grafico de barras en texto.

## Como ejecutarlo
1. Abre la carpeta en VS Code.
2. Entra a la carpeta `src`.
3. Ejecuta:

```bash
python agrodata_mini.py
```

## Por que este proyecto se ve profesional
- Usa un conjunto de datos amplio.
- Aplica logica de programacion con secuencia, condicionales y ciclos.
- Organiza archivos como un mini proyecto real.
- Genera analisis y reporte.
- No requiere instalar librerias externas.

## Ideas de mejora
- agregar visualizaciones con matplotlib;
- usar pandas para analisis mas avanzado;
- exportar a CSV y JSON;
- conectar una base SQLite;
- crear dashboard web con Streamlit.

## Nota tecnica
El proyecto usa solo bibliotecas estandar de Python, para que sea facil de correr sin instalar dependencias.
