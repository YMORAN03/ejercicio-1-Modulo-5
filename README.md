## Transformaciones en Power BI – Proceso de Limpieza y Modelado
## se cargó correctamente el archivo provisto. adjunto pantalla cone videncia
<img width="833" height="427" alt="image" src="https://github.com/user-attachments/assets/3ed5d1da-55a2-4b2f-8510-cd9fe11c9386" />

## Documentación- explicar:
### Qué transformaciones realizaste y en qué orden.
1. Renombrado de columnas
Captura: antes y después de cambiar NAME → Nombre.
Justificación: “Se aplicó snake_case/nombres en español para mayor legibilidad”.
<img width="395" height="178" alt="image" src="https://github.com/user-attachments/assets/21b37f18-6eae-412d-9ef0-9c18bb9298db" />

2. Corrección de tipos de datos. Conversión de FECHA_INICIO_VENTA → Date.
Justificación: “Fechas en formato Date para filtros temporales; IDs como Whole Number para optimizar relaciones”.

3.revise que los montos estén en formato DECIMAL 
4.revise que los IDs estén en formato Text
5.eliminé filas duplicadas

### Cómo resolviste los valores nulos y duplicados encontrados.
Paso 1 “Eliminar duplicados”.
Paso 2 reemplazo de valores nulos.
Justificación: “Se eliminan duplicados para evitar inconsistencias; los nulos se reemplazan por null o ‘Sin dato’ para no distorsionar cálculos”.
<img width="599" height="326" alt="image" src="https://github.com/user-attachments/assets/2ac7da23-face-47f2-aeef-24daa04a1df5" />


### Qué criterio usaste para separar los datos del cliente de los de la transacción.
Use el criterio de descartar los datos de las ventas y los datos del producto, quedándome finalmente los datos que puedo vincular con el cliente como por ejemplo Ubicación.
evidencia final
<img width="656" height="432" alt="image" src="https://github.com/user-attachments/assets/14ef5145-3c7b-489f-8208-dde31c6b01fb" />

