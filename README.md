# Andes Retail Group: Dashboard de desempeño comercial 2024–2025

Dashboard interactivo en Power BI que responde una pregunta para una empresa de retail: **¿por qué cayeron los ingresos en 2025 y dónde?**

## Contexto del negocio
Andes Retail Group vende productos de Deportes, Electrónica, Hogar y Ropa en Perú, Chile y Colombia. La dirección necesita ver con claridad el desempeño de 2024 frente a 2025 y una recomendación sobre dónde actuar.

## Dataset
- ~5,000 pedidos (2024–2025), dataset proporcionado por el curso.
- Columnas: ID de pedido, fecha, estación, ID de cliente, segmento de cliente, región, país, categoría de producto, unidades vendidas, precio unitario, ingresos y costo.

## Proceso
1. **Exploración:** carga del Excel en Power BI y revisión del perfil de columnas sobre todos los datos.
2. **Preparación de datos (Power Query):** fecha con configuración regional español (Latinoamérica), corrección de tipos numéricos y columna condicional `Nivel_Venta` (Venta Alta si Ingresos ≥ 1000, de lo contrario Venta Baja).
3. **Medidas (DAX):** ingresos totales, pedidos, clientes únicos y ticket promedio, con `FORMAT` para mostrar los números completos en las tarjetas.
4. **Diseño:** dos páginas según jerarquía, contraste y alineación: una vista **General** (Overview) y una vista de **Detalle**.
5. **Narrativa:** un SCQA (Situación, Complicación, Pregunta, Respuesta) por página y un mensaje asíncrono tipo Slack.

## Dashboard
### Vista General
<img width="937" height="534" alt="image" src="https://github.com/user-attachments/assets/79313ce1-fde9-4da0-9c0a-9b5011daa7ff" />


Tarjetas KPI, ingresos mensuales 2024 vs. 2025, ingresos por país y por categoría, filtro por año.

### Vista Detalle
<img width="929" height="528" alt="image" src="https://github.com/user-attachments/assets/dd53978f-e8ba-40de-88ef-0e67910a30f0" />


Ingresos por estación, categoría × nivel de venta, segmento × región y una tabla por categoría con pedidos, clientes únicos, ingresos y costo.

## Hallazgos principales
- Los ingresos bajaron **6.8 %** (2.86 M → 2.67 M), con menos pedidos (−3.9 %), menos clientes únicos (−5.2 %) y un ticket promedio menor (−3.0 %).
- La caída se concentra en **diciembre (−18 %), febrero (−16 %) y enero (−15 %)**, la temporada alta de verano.
- Bajaron **Electrónica (−11 %), Ropa (−10 %) y Deportes (−9 %)**; **Hogar creció 3 %**.
- El margen se mantuvo en ~35 % en ambos años, así que el problema es de **volumen, no de rentabilidad**.

## Recomendación
Reforzar Electrónica y Ropa en la temporada de verano y tomar el desempeño de Hogar como referencia.

## Archivos
- `Andes_Retail_Dashboard_Final.pbix`: archivo de Power BI (se abre con Power BI Desktop)
- `Andes_Retail_Group_2024_2025.xlsx`: dataset
- `images/`: capturas del dashboard
- `Andes_Retail_Dashboard.pdf`: exportación en PDF

## Herramientas
Power BI Desktop, Power Query, DAX.

---

## English summary
Power BI dashboard analyzing 2024–2025 sales for Andes Retail Group (~5,000 orders across Peru, Chile and Colombia). Data was prepared in Power Query (date locale, numeric types, conditional column) and summarized with DAX measures. The two-page report (Overview and Detail) shows that revenue fell 6.8 % in 2025, driven by fewer orders in Electronics, Clothing and Sports, mostly during the summer peak (Dec–Feb), while the margin stayed at ~35 %. Home was the only category that grew (+3 %). Each page includes an SCQA narrative, and the recommendation is to reinforce Electronics and Clothing in summer.
