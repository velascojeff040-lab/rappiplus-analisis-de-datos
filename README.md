# RappiPlus · De datos a decisiones de negocio

![Python](https://img.shields.io/badge/Python-pandas%20%7C%20SciPy-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-PostgreSQL-336791?logo=postgresql&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-Public-E97627?logo=tableau&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

Proyecto de análisis de datos de punta a punta sobre **RappiPlus**, un servicio de compras y suscripción en línea (enero-junio de 2025, Argentina, Colombia y México). Cubre calidad de datos, rentabilidad, funnel de conversión, retención por cohortes, un test A/B y dashboards ejecutivos en Tableau Public.

**Dashboards:** [Ver en Tableau Public](https://public.tableau.com/app/profile/jefferson.velasco/viz/ProyectoRappiPlus_17962258470800/OverviewEjecuivo)

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/velascojeff040-lab/rappiplus-analisis-de-datos/blob/main/notebooks/proyecto_rappiplus.ipynb)

<!--
  Cuando agregues las capturas a la carpeta images/, quita este comentario:

  ![Overview Ejecutivo](images/01_overview_ejecutivo.png)
  ![Detalle / Drill-through](images/02_detalle_drill_through.png)
-->

---

## Resumen

| Revenue | Costo de productos | Marketing | Profit | Ticket promedio |
|:---:|:---:|:---:|:---:|:---:|
| **$51.987.462** | **$43.124.018** | **$2.871.844** | **$5.991.600** | **$2.079,50** |

## Preguntas de negocio

1. **Datos:** ¿se puede confiar en ellos?
2. **Rentabilidad:** ¿el negocio es rentable?
3. **Funnel:** ¿en qué etapa se pierden los usuarios?
4. **Retención:** ¿los usuarios regresan?
5. **Experimento:** ¿el cambio en el checkout genera impacto?
6. **Comunicación:** ¿cómo presentar los resultados a la dirección?

## Metodología

| Paso | Qué se hizo | Herramienta |
|---|---|---|
| 1. Calidad de datos | Revisión de nulos, duplicados, fechas, categorías, montos y anomalías; exportación de datasets limpios | Python (pandas) |
| 2. Rentabilidad | Revenue, costos, marketing, profit, ticket promedio, productos más vendidos y gasto por canal, con y sin pedidos atípicos | Python (pandas) |
| 3. Funnel de conversión | Usuarios únicos y conversión entre etapas, de `first_visit` a `purchase` | SQL (PostgreSQL) |
| 4. Retención por cohortes | Cohortes mensuales de registro, retención semanal y comparación por tipo de plan | SQL + matplotlib |
| 5. Test estadístico | z-test de dos proporciones (verificado con chi-cuadrado) e intervalo de confianza del 95 % | Python (SciPy) |
| 6. Dashboards | Overview ejecutivo y detalle con drill-through | Tableau Public |

## Hallazgos clave

| Contexto | Hallazgo | Impacto |
|---|---|---|
| **Rentabilidad** | Profit positivo de $5,99M sobre $51,99M de revenue, antes de otros gastos operativos. | El resultado es preliminar: hay 80 pedidos sin costo calculable. |
| **Pedidos atípicos** | 10 pedidos de `Laptop-Gaming-16GB` (entre 10.000 y 20.000 unidades) concentran cerca del 81 % del revenue. Sin ellos, el revenue es de ≈ $9,64M. | El resultado global depende de esos registros; hay que validar si son reales. |
| **Producto en pérdida** | `Laptop-Gaming-16GB` tiene profit bruto negativo sin atípicos: su costo unitario ($280,68) supera el precio de venta en muchos pedidos. | Revisar la política de precios de ese producto. |
| **Marketing** | Inversión repartida: Social 34,0 %, Organic 33,9 % y Paid Search 32,1 %. | Sin concentración en un solo canal. |
| **Funnel** | 6.240 de 7.796 usuarios (80,04 %) completan la compra. La mayor fuga está entre `begin_checkout` y `add_payment_info` (−13,29 %, 958 usuarios). | Simplificar el pago, mostrar el costo total antes y ampliar medios de pago. |
| **Retención** | La retención semanal es estable en ≈ 42 %. El plan pagado retiene ≈ 61 % frente a ≈ 36 % del plan free. | Es una asociación, no una causa: conviene validarla con un experimento. |
| **Test A/B** | El checkout nuevo convirtió 16,29 % frente a 15,69 % (+0,60 p.p.), con p-valor = 0,4161. | No hay evidencia estadística suficiente: no se recomienda implementarlo como mejora comprobada. |

## Recomendaciones

- Revisar la política de precios de `Laptop-Gaming-16GB`, y con menor urgencia la de `Blender-XL-Red` y `Jacket-Winter-M`.
- Validar con el área comercial si los 10 pedidos atípicos son reales o errores de registro.
- Registrar el identificador de campaña o canal en cada pedido para medir el retorno de marketing.
- Atacar la fuga del checkout y repetir el test A/B con cambios más específicos y una muestra mayor.
- Aumentar la conversión de free a paid y reactivar a los usuarios free durante su primera semana.

## Limitaciones

- El profit no incluye otros gastos operativos, y 80 pedidos (30 sin producto y 50 sin cantidad) no tienen costo calculable.
- Los 4 pedidos con cantidades negativas se conservaron como posibles devoluciones, aunque los datos no lo confirman.
- Los datos cubren de enero a junio de 2025, por lo que no hay comparación interanual.
- La retención por plan muestra una asociación y no demuestra causalidad.

## Datos

Los datasets limpios están en `data/` (resultado del Paso 1 del notebook):

| Archivo | Registros | Contenido |
|---|---:|---|
| `orders_clean.csv` | 25.000 | Pedidos: `id_pedido`, `id_usuario`, `fecha_hora_pedido`, `pais`, `dispositivo`, `fuente_referencia`, `nombre_producto`, `categoria_producto`, `cantidad`, `precio_unitario`, `monto_descuento`, `monto_total`, `pedido_atipico` |
| `catalog_clean.csv` | 7 | Catálogo: `nombre_producto`, `categoria_producto`, `costo_unitario`, `proveedor` |
| `marketing_clean.csv` | 1.620 | Inversión: `fecha`, `pais`, `id_campaña`, `canal`, `gasto` |

`pedido_atipico` marca los pedidos con más de 100 unidades. Los datos de eventos, usuarios y actividad de los Pasos 3 y 4 no se incluyen en el repositorio (ver "Limitaciones de reproducibilidad").

## Estructura del repositorio

```
rappiplus-analisis-de-datos/
├── data/
│   ├── orders_clean.csv
│   ├── catalog_clean.csv
│   └── marketing_clean.csv
├── images/
├── notebooks/
│   └── proyecto_rappiplus.ipynb
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

## Cómo reproducirlo

No hace falta instalar nada. Haz clic en el botón de Colab, inicia sesión con tu cuenta de Google y sigue estos pasos:

1. Pulsa **Conectar**, arriba a la derecha.
2. **Pasos 1 y 2:** ve a la primera celda de código del Paso 3 y elige **Entorno de ejecución → Ejecutar anteriores**. Descarga los datos originales desde URLs públicas, los limpia y calcula los indicadores. Debes obtener un revenue de $51.987.462,26 y un profit de $5.991.600,32.
3. **Pasos 3 y 4:** sáltalos. Consultan una base de datos PostgreSQL del programa de formación a la que no hay acceso público, así que la conexión falla (ver la sección siguiente). Sus consultas y resultados ya están guardados en el notebook y se pueden leer sin ejecutarlos.
4. **Paso 5:** ejecuta las celdas una por una con `Shift + Enter`. Descarga el archivo del experimento y debes obtener Z = 0,813 y p-valor = 0,4161.

No uses "Ejecutar todo", porque se detiene en el primer error, que ocurre en el Paso 3. Los CSV limpios que genera el notebook se borran al cerrar la sesión de Colab; los que usé en Tableau están en `data/`.

Para ejecutarlo en tu computador, en lugar de Colab, descarga el repositorio, instala las dependencias con `pip install -r requirements.txt` y abre el notebook con Jupyter. En Linux y Mac usa `python3` y `pip3`.

## Limitaciones de reproducibilidad

Los pasos 3 (funnel de conversión) y 4 (retención por cohortes) usan tres tablas de una base de datos PostgreSQL del programa de formación: `events`, `users` y `user_activity`. Esos datos no son públicos y no están en este repositorio, así que **estos dos pasos no se pueden reproducir** sin acceso a esa base.

Lo que sí está disponible:

- Las consultas SQL y sus resultados, guardados en el notebook.
- La estructura mínima de las tablas: `events` (`id_usuario`, `nombre_evento`), `users` (`id_usuario`, `fecha_registro`, `tipo_plan`) y `user_activity` (`id_usuario`, `dias_despues_registro`, `activo`).

Quien disponga de datos con esa estructura puede ejecutar las mismas consultas cambiando la conexión del notebook, aunque los resultados serán distintos.

## Autor

**Jefferson Velasco** · [Perfil en Tableau Public](https://public.tableau.com/app/profile/jefferson.velasco)

## Licencia

Distribuido bajo licencia MIT. Ver [LICENSE](LICENSE).
