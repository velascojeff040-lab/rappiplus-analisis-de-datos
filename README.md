# RappiPlus: de datos a decisiones de negocio

Análisis de punta a punta de RappiPlus, un servicio de compras y suscripción en línea (enero a junio de 2025, Argentina, Colombia y México). Evalué la calidad de los datos, la rentabilidad, el funnel de conversión, la retención de usuarios y un test A/B del checkout, y presenté los resultados en dos dashboards de Tableau.

**Dashboards:** [Ver en Tableau Public](https://public.tableau.com/app/profile/jefferson.velasco/viz/ProyectoRappiPlus_17962258470800/OverviewEjecuivo)

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/velascojeff040-lab/rappiplus-analisis-de-datos/blob/main/notebooks/proyecto_rappiplus.ipynb)

<!--
Cuando agregues las capturas a la carpeta images/, quita este comentario:

![Overview Ejecutivo](images/01_overview_ejecutivo.png)
![Detalle y drill-through](images/02_detalle_drill_through.png)
-->

## Qué hice

1. **Calidad de datos (Python):** revisé nulos, duplicados, fechas, categorías y consistencia de montos. Eliminé 100 pedidos duplicados, recuperé categorías y canales faltantes a partir de otras columnas y conservé los valores que no se podían corregir sin suponer.
2. **Rentabilidad (Python):** calculé revenue, costo de productos, inversión en marketing y profit, con y sin los pedidos atípicos.
3. **Funnel de conversión (SQL):** medí los usuarios únicos en cada etapa, de la primera visita a la compra.
4. **Retención (SQL):** analicé cohortes mensuales de registro y la retención semanal, también por tipo de plan.
5. **Test A/B (Python):** z-test de dos proporciones, verificado con chi-cuadrado, e intervalo de confianza del 95 %.
6. **Dashboards (Tableau):** un resumen ejecutivo y una vista de detalle con drill-through por producto.

## Resultados principales

- **Rentabilidad:** el revenue fue de $51.987.462 y el profit de $5.991.600, después de $43.124.018 en costos de productos y $2.871.844 en marketing. El resultado es preliminar: no incluye otros gastos operativos y 80 pedidos no tienen costo calculable.
- **Pedidos atípicos:** 10 pedidos de `Laptop-Gaming-16GB`, de entre 10.000 y 20.000 unidades cada uno, concentran cerca del 81 % del revenue. Sin ellos, el revenue es de unos $9,64M. Es el hallazgo que más condiciona la lectura del negocio.
- **Producto en pérdida:** sin los atípicos, `Laptop-Gaming-16GB` tiene profit bruto negativo, porque su costo unitario ($280,68) supera el precio de venta en muchos pedidos.
- **Funnel:** 6.240 de 7.796 usuarios (80,04 %) completan la compra. La mayor fuga ocurre entre iniciar el checkout y registrar el pago, donde se pierde el 13,29 % de los usuarios.
- **Retención:** alrededor del 42 % de los usuarios sigue activo cada semana y no cae entre la semana 1 y la 3. El plan pagado retiene cerca del 61 % frente a cerca del 36 % del plan free. Es una asociación y no demuestra causalidad.
- **Test A/B:** el checkout nuevo convirtió 16,29 % frente a 15,69 % del control (+0,60 puntos porcentuales), con p-valor de 0,4161. La diferencia no es estadísticamente significativa, así que no recomiendo implementarlo como una mejora comprobada.

## Recomendaciones

- Validar con el área comercial si los 10 pedidos atípicos son reales o errores de registro.
- Revisar el precio de `Laptop-Gaming-16GB`.
- Registrar el canal o la campaña en cada pedido para poder medir el retorno de marketing.
- Repetir el test A/B con cambios más específicos en el pago y una muestra mayor.

## Limitaciones

- Los datos cubren seis meses, así que no hay comparación interanual.
- Conservé 4 pedidos con cantidades negativas como posibles devoluciones; los datos no lo confirman.
- El profit no incluye otros gastos operativos.

## Cómo reproducirlo

No hace falta instalar nada. Haz clic en el botón de Colab, inicia sesión con tu cuenta de Google y sigue estos pasos:

1. Pulsa **Conectar**, arriba a la derecha.
2. **Pasos 1 y 2:** ve a la primera celda de código del Paso 3 y elige **Entorno de ejecución → Ejecutar anteriores**. Descarga los datos originales, los limpia y calcula los indicadores. Debes obtener un revenue de $51.987.462,26 y un profit de $5.991.600,32.
3. **Pasos 3 y 4:** no los ejecutes (ver la sección siguiente).
4. **Paso 5:** ejecuta las celdas una por una con `Shift + Enter`. Debes obtener Z = 0,813 y p-valor = 0,4161.

No uses "Ejecutar todo", porque se detiene en el primer error, que ocurre en el Paso 3. Los CSV limpios que genera el notebook se borran al cerrar la sesión de Colab; los que usé en Tableau están en `data/`.

## Limitaciones de reproducibilidad

Los pasos 3 (funnel de conversión) y 4 (retención por cohortes) usan tablas de una base de datos PostgreSQL del programa de formación (`events`, `users` y `user_activity`). Esos datos no son públicos y no están en este repositorio, así que **estos dos pasos no se pueden reproducir** sin acceso a esa base.

Lo que sí está disponible:

- Las consultas SQL y sus resultados, guardados en el notebook.
- La descripción de las tablas necesarias: `events` (`id_usuario`, `nombre_evento`), `users` (`id_usuario`, `fecha_registro`, `tipo_plan`) y `user_activity` (`id_usuario`, `dias_despues_registro`, `activo`).

Quien disponga de datos con esa estructura puede ejecutar las mismas consultas cambiando la conexión del notebook, aunque los resultados serán distintos.

## Estructura

```
data/        orders_clean.csv, catalog_clean.csv, marketing_clean.csv
notebooks/   proyecto_rappiplus.ipynb
images/      capturas de los dashboards
```

**Herramientas:** Python (pandas, SciPy, matplotlib), SQL (PostgreSQL), Tableau Public.

**Autor:** Jefferson Velasco · Licencia MIT
