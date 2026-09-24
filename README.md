# 📄 Generador Automático de Presupuestos en PDF

Script en Python (Jupyter Notebook) que solicita al usuario los datos de un proyecto (descripción, horas estimadas, valor por hora y plazo), calcula el valor total y genera automáticamente un archivo PDF con el presupuesto, usando una plantilla de imagen como fondo.

---

## 📋 Descripción

Este proyecto automatiza la creación de presupuestos en formato PDF a partir de unos pocos datos ingresados por el usuario:

1. **Solicita** los datos del proyecto por consola (`input`).
2. **Calcula** el valor total multiplicando las horas estimadas por el valor de la hora.
3. **Genera** un PDF con formato predefinido, insertando los datos en posiciones específicas sobre una plantilla de imagen (`Template.png`).

Es un ejemplo sencillo y práctico de **automatización de documentos** con Python.

---

## 🛠️ Tecnologías y Librerías

| Librería | Uso |
|----------|-----|
| `fpdf` | Creación y generación del archivo PDF |
| `input()` | Captura de datos por consola (built-in) |

---

## 📦 Instalación

Instala la dependencia necesaria con:

```bash
pip install fpdf
