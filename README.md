# 📊 Proyecto de Análisis de Datos: Tiendas del Sr. Juan

## 📌 Descripción
Este proyecto realiza un análisis de datos sobre las **4 tiendas del Sr. Juan**, con el objetivo de identificar cuál de ellas debería venderse por ser la menos eficiente y más problemática.  
El análisis se desarrolló en **Google Colab** utilizando **Python y Pandas**.

---

## 🗂️ Datos
- Se trabajó con 4 DataFrames: `tienda`, `tienda2`, `tienda3`, `tienda4`.
- Cada DataFrame contiene información sobre:
  - Precio de los productos
  - Categoría del producto
  - Calificación de clientes
  - Producto vendido
  - Costo de envío

---

## 🔎 Análisis realizado

1. **Facturación total por tienda**  
   ```python
   ingreso_total1 = tienda['Precio'].sum()
   ingreso_formateado1 = '{:,.0f}'.format(ingreso_total1)
   print(f'El ingreso total de la tienda 1 es: {ingreso_formateado1}')

2-  **Ventas por categorías de producto**
conteo_categoria = tienda.groupby('Categoría del Producto').size()
conteo_ordenado = conteo_categoria.sort_values(ascending=False)
print("Cantidad de productos vendidos Tienda1")
print(conteo_ordenado)

3- **Calificación promedio de cliente**

promedio_directo = tienda['Calificación'].mean()
promedio_redondeado1 = round(promedio_directo, 2)
print(f'La calificación promedio de la tienda es: {promedio_redondeado1}')

4- **Productos más y menos vendidos**

conteo_productos_series = tienda['Producto'].value_counts()
df_conteo = conteo_productos_series.reset_index()
df_conteo.columns = ['Producto', 'Cantidad_Vendida']

print("PRODUCTOS MÁS VENDIDOS (5):")
productos_mas_vendidos = df_conteo.head(5)
print(productos_mas_vendidos)

5- **Costo de envío promedio**
promedio_directo = tienda['Costo de envío'].mean()
envio_redondeado1 = round(promedio_directo, 2)
print(f'Costo de envío promedio para tienda 1 es : {envio_redondeado1}')


---

