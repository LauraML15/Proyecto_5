# 📊 Análisis de Tarifas de Megaline  

Este proyecto corresponde al rol de **Analista de Datos** en la empresa **Megaline**, un operador de telecomunicaciones que ofrece a sus clientes dos planes de prepago: **Surf** y **Ultimate**.  

El objetivo es **determinar cuál de los planes genera más ingresos** con base en el análisis de 500 clientes, su consumo de llamadas, mensajes y datos durante 2018.  

---

## 📂 Datos utilizados  
Se trabajó con cinco tablas:  
- **users** → información de clientes (edad, ciudad, plan, fecha de registro).  
- **calls** → duración de llamadas por usuario.  
- **messages** → SMS enviados.  
- **internet** → uso de datos (MB).  
- **plans** → descripción de cada plan (costos, límites, cargos extra).  

---

## 📊 Análisis realizado  
- Descripción estadística de consumo mensual (media, varianza, desviación estándar).  
- Histogramas de uso (minutos, SMS, datos).  
- Comparación de ingresos por plan.  

---

## 🧪 Pruebas de hipótesis  
1. **El ingreso promedio entre Surf y Ultimate difiere** → ✅ Confirmado (son significativamente distintos).  
2. **El ingreso promedio de usuarios en NY-NJ difiere de otras regiones** → ❌ No confirmado (no hay diferencias).  

---

## 📌 Conclusiones  
- **Ultimate genera más ingresos promedio** y es más estable, cubriendo mejor las necesidades de los clientes.  
- **Surf depende de cargos adicionales**, lo que lo hace más variable en ingresos.  
- No se encontraron diferencias significativas en ingresos por ubicación geográfica.  

---

## ⚙️ Tecnologías utilizadas  
- Python (pandas, numpy, matplotlib, seaborn, scipy)  
- Jupyter Notebook  

---

✍️ **Autora:** Laura Montoya Lucio  
🔗 [LinkedIn](https://www.linkedin.com/in/lauramontoyalucio)  
📧 lauramontoyalucio@gmail.com  
