# 🎓 Sistema de Reconocimiento Facial con IA

**Proyecto de Inteligencia Artificial - Clasificación de Imágenes**

Este proyecto implementa un sistema de reconocimiento facial en tiempo real utilizando **Transfer Learning** con **MobileNetV2** y **TensorFlow.js** para ejecutarse directamente en el navegador.

---

## 📋 Descripción del Proyecto

El sistema es capaz de clasificar imágenes en **3 categorías**:
- ✅ **Gerardo** - Persona reconocida
- ⚠️ **Desconocido** - Persona no reconocida
- 🔲 **Vacío** - Sin personas en la imagen

### Características Principales

- 🚀 **Ejecución en tiempo real** en el navegador (sin servidor)
- 🧠 **Transfer Learning** con MobileNetV2 pre-entrenado en ImageNet
- 📊 **Data Augmentation** para mejorar la precisión con pocos datos
- 🎯 **Interfaz web intuitiva** con Bootstrap 5
- 📱 **Compatible** con cámaras web y móviles

---

## 🛠️ Tecnologías Utilizadas

### Backend (Entrenamiento)
- **Python 3.x**
- **TensorFlow / Keras 3**
- **Google Colab** (entrenamiento en la nube)
- **MobileNetV2** (arquitectura base)

### Frontend (Inferencia)
- **HTML5 / CSS3 / JavaScript**
- **TensorFlow.js 3.18.0**
- **Bootstrap 5**
- **WebRTC** (acceso a cámara)

---

## 📁 Estructura del Proyecto

```
Entrenamiento-IA/
├── index.html                          # Aplicación web principal
├── capturar_fotos.html                 # Herramienta para capturar dataset
├── transfer_learning_v2_3clases.ipynb  # Notebook de entrenamiento (Colab)
├── model.json                          # Arquitectura del modelo
├── group1-shard1of3.bin               # Pesos del modelo (parte 1)
├── group1-shard2of3.bin               # Pesos del modelo (parte 2)
├── group1-shard3of3.bin               # Pesos del modelo (parte 3)
├── favicon-*.png                       # Iconos de la aplicación
└── README.md                           # Este archivo
```

---

## 🚀 Cómo Usar el Proyecto

### Opción 1: Probar la Aplicación Web (Recomendado)

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/perez-gerardo/Entrenamiento-IA.git
   cd Entrenamiento-IA
   ```

2. **Abrir `index.html` en el navegador:**
   - Doble clic en `index.html`, o
   - Usar un servidor local (recomendado):
     ```bash
     python -m http.server 8000
     ```
   - Abrir en el navegador: `http://localhost:8000`

3. **Permitir acceso a la cámara** cuando el navegador lo solicite

4. **¡Listo!** El sistema comenzará a clasificar en tiempo real

### Opción 2: Entrenar tu Propio Modelo

1. **Capturar fotos para el dataset:**
   - Abrir `capturar_fotos.html` en el navegador
   - Tomar 30-50 fotos de cada categoría
   - Descargar las fotos

2. **Entrenar en Google Colab:**
   - Abrir `transfer_learning_v2_3clases.ipynb` en [Google Colab](https://colab.research.google.com/)
   - Subir las fotos capturadas
   - Ejecutar todas las celdas (Runtime → Run all)
   - Descargar el modelo generado (`modelo_gerardo_tfjs.zip`)

3. **Reemplazar el modelo:**
   - Extraer el ZIP descargado
   - Reemplazar `model.json` y los archivos `.bin` en el proyecto
   - Recargar `index.html`

---

## 🧠 Arquitectura del Modelo

### Transfer Learning con MobileNetV2

```
Input (224x224x3)
      ↓
  Rescaling (normalización)
      ↓
MobileNetV2 (congelado)
      ↓
GlobalAveragePooling2D
      ↓
Dropout (0.2)
      ↓
Dense (128, ReLU)
      ↓
Dropout (0.5)
      ↓
Dense (3, Softmax)
```

### Data Augmentation

Para mejorar la precisión con pocos datos de entrenamiento, se aplican las siguientes transformaciones:

- 🔄 **Rotación:** ±30°
- ↔️ **Desplazamiento horizontal/vertical:** ±20%
- 🔍 **Zoom:** 0.7x - 1.4x
- 📐 **Cizallamiento:** ±20%
- 🪞 **Volteo horizontal**
- 💡 **Variación de brillo:** ±30%

---

## 📊 Resultados del Entrenamiento

| Métrica | Entrenamiento | Validación |
|---------|---------------|------------|
| **Accuracy** | ~95% | ~90% |
| **Loss** | ~0.15 | ~0.25 |

*Nota: Los resultados pueden variar según la calidad y cantidad del dataset.*

---

## 🎯 Casos de Uso

- 🔐 **Control de acceso** basado en reconocimiento facial
- 📸 **Clasificación automática** de fotos personales
- 🎓 **Proyecto educativo** de Machine Learning
- 🧪 **Prototipo** para sistemas de seguridad

---

## 🐛 Solución de Problemas

### El modelo no carga
- ✅ Verificar que `model.json` y los archivos `.bin` estén en la misma carpeta que `index.html`
- ✅ Usar un servidor local en lugar de abrir el archivo directamente
- ✅ Limpiar caché del navegador (Ctrl + Shift + Delete)

### La cámara no funciona
- ✅ Verificar permisos de cámara en el navegador
- ✅ Usar HTTPS o localhost (WebRTC requiere conexión segura)
- ✅ Probar en otro navegador (Chrome/Edge recomendados)

### Predicciones incorrectas
- ✅ Entrenar con más fotos (mínimo 30 por categoría)
- ✅ Asegurar buena iluminación al capturar fotos
- ✅ Variar ángulos y expresiones en el dataset

---

## 📚 Referencias

- [TensorFlow.js Documentation](https://www.tensorflow.org/js)
- [MobileNetV2 Paper](https://arxiv.org/abs/1801.04381)
- [Transfer Learning Guide](https://www.tensorflow.org/tutorials/images/transfer_learning)
- [Data Augmentation Techniques](https://www.tensorflow.org/tutorials/images/data_augmentation)

---

## 👨‍💻 Autor

**Gerardo Pérez**
- GitHub: [@perez-gerardo](https://github.com/perez-gerardo)
- Proyecto: [Entrenamiento-IA](https://github.com/perez-gerardo/Entrenamiento-IA)

---

## 📄 Licencia

Este proyecto es de código abierto y está disponible para fines educativos.

---

## 🙏 Agradecimientos

- Google Colab por proporcionar GPU gratuita para entrenamiento
- TensorFlow.js por permitir ML en el navegador
- Bootstrap por los componentes UI

---

**⭐ Si este proyecto te fue útil, no olvides darle una estrella en GitHub!**