# 🔋 E.R.A. Source - Fuente de Alimentación Regulable
> **Proyecto de Infraestructura de Laboratorio** · *Semillero de Investigación ERA (Electrónica, Robótica y Automatización)*

E.R.A. Source es una fuente de alimentación regulada y estabilizada de diseño analógico, desarrollada específicamente para suplir las necesidades energéticas en el banco de pruebas del laboratorio de robótica. El diseño se enfoca en entregar una señal de voltaje limpia, con baja tasa de rizado y protección contra sobrecorrientes, garantizando la integridad de los prototipos electrónicos y sistemas embebidos bajo prueba.

---

## 📐 Registro de Diseño y Prototipado Físico

Para lograr un producto de calidad de laboratorio, el desarrollo se dividió en una etapa de modelado mecánico asistido por computadora (CAD) y una etapa de manufactura y ensamble final:

| 📐 Diseño Mecánico 3D (CAD) | 🔬 Prototipo Físico Terminado |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/b0900ce1-6867-4afd-bd95-95ffc5e6c774" width="310" alt="E.R.A. Source CAD Design"> | <img src="https://github.com/user-attachments/assets/3d2feacd-a034-468b-a708-7310c98baef0" width="310" alt="E.R.A. Source Producto Real"> |

---

## 🛠️ Arquitectura y Etapas de Potencia Analógica

El circuito interno de la fuente de alimentación implementa de manera estricta las cuatro etapas de la electrónica de potencia lineal:

1. **Transformación:** Reducción del voltaje de la red eléctrica comercial ($110\text{V}_{AC}$) a niveles seguros de baja tensión AC.
2. **Rectificación:** Conversión de onda completa mediante un puente de diodos integrado para transformar la corriente alterna en pulsante.
3. **Filtrado:** Banco de capacitores electrolíticos robusto calculado matemáticamente para reducir el factor de rizado a menos del $1\%$.
4. **Regulación y Control:** Etapa lineal encargada de estabilizar el voltaje de salida frente a variaciones de carga, permitiendo un ajuste preciso mediante potenciómetros.

---

## 🎯 Especificaciones Técnicas del Proyecto

* **Tipo de Regulación:** Lineal Analógica.
* **Interfaz de Usuario:** Voltímetro/Amperímetro digital integrado en el panel frontal para monitoreo en tiempo real.
* **Protección:** Sistema de gestión térmica pasiva mediante disipador de calor de aluminio y fusible de protección contra sobrecorrientes.
* **Gabinete:** Chasis cerrado de alta resistencia diseñado a la medida para entornos de trabajo pesado en laboratorio.
