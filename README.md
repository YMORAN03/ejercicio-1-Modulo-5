## Transformaciones en Power BI – Proceso de Limpieza y Modelado
## 1. se cargó correctamente el archivo provisto.
Acción: Se importó el archivo Excel en Power BI Desktop utilizando el conector adecuado.
Captura:
Justificación: Validar que los datos se carguen sin errores es esencial para evitar inconsistencias posteriores.
<img width="833" height="427" alt="image" src="https://github.com/user-attachments/assets/3ed5d1da-55a2-4b2f-8510-cd9fe11c9386" />

## 2. Documentación- explicar:
### Qué transformaciones realizaste y en qué orden.
a. Renombrado de columnas
Captura: antes y después de cambiar NAME → Nombre.
Justificación: “Se aplicó snake_case/nombres en español para mayor legibilidad”.
<img width="395" height="178" alt="image" src="https://github.com/user-attachments/assets/21b37f18-6eae-412d-9ef0-9c18bb9298db" />

b. Corrección de tipos de datos. Conversión de FECHA_INICIO_VENTA → Date.
Justificación: “Fechas en formato Date para filtros temporales; IDs como Whole Number para optimizar relaciones”.

## 3. Corrección de tipos de datos
Acción:
Fechas → Date
Montos → Decimal Number
IDs → Whole Number (cuando son numéricos)
Justificación: Permite filtros temporales, cálculos precisos y relaciones eficientes en el modelo.

### 4. Cómo resolviste los valores nulos y duplicados encontrados.
Paso 1 “Eliminar duplicados”.
Paso 2 reemplazo de valores nulos.
Justificación: “Se eliminan duplicados para evitar inconsistencias; los nulos se reemplazan por null o ‘Sin dato’ para no distorsionar cálculos”.
<img width="599" height="326" alt="image" src="https://github.com/user-attachments/assets/2ac7da23-face-47f2-aeef-24daa04a1df5" />


### 5. 3. Normalización de tablas
Acción: Se separaron los datos en dos tablas:
Clientes 
Transacciones
Justificación: Implementa un modelo relacional tipo Esquema Estrella, facilitando relaciones y análisis.
caputra: 
<img width="478" height="236" alt="image" src="https://github.com/user-attachments/assets/ff5d4bf4-36b0-4dc6-8211-3bc50504c014" />
