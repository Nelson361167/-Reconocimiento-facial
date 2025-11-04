#  Reconocimiento Facial en Tiempo Real desde Cámara de Celular

Este proyecto implementa un sistema de reconocimiento facial en tiempo real utilizando una red neuronal convolucional (CNN) entrenada con imágenes locales. El modelo se despliega conectándose a la cámara IP de un celular, permitiendo identificar personas en formato vertical con alta precisión.

---

##  Objetivo

Desarrollar una solución accesible y educativa para reconocer rostros en tiempo real desde la cámara de un celular, utilizando aprendizaje profundo y datos locales organizados por clase.

---

##  Fases del Proyecto

### 1. Comprensión del Negocio
- Reconocimiento facial en tiempo real.
- Uso de imágenes locales organizadas por persona.

### 2. Comprensión de los Datos
- Las imágenes están en carpetas por clase dentro de `LosDeMiCodigo`.
- Se redimensionan a 64x64 píxeles.

### 3. Preparación de los Datos
- Se escalan y dividen en entrenamiento (80%) y validación (20%) usando `ImageDataGenerator`.

### 4. Modelado
- Se define una CNN con capas `Conv2D`, `MaxPooling2D`, `Flatten`, `Dense` y `Dropout`.
- Se entrena con `categorical_crossentropy` y `adam`.

### 5. Evaluación
- Se genera una matriz de confusión y un reporte de clasificación.
- Se visualiza la precisión por época.

### 6. Despliegue
- El modelo se guarda como `modelo_reconocimiento_facial.h5`.
- Se conecta a la cámara IP del celular (`http://192.168.43.1:8080/video`) para reconocimiento en vivo.

---

##  Requisitos

- Python 3.8+
- TensorFlow
- OpenCV
- scikit-learn
- Matplotlib
- Imágenes organizadas por clase en carpetas
- desargar de la playstore ip webcam

Instalación de dependencias:

```bash
pip install tensorflow opencv-python scikit-learn matplotlib

### Ejecución
inicia servidor en ip webcam, obtendras la direccion ip que pondras en el final del codigo

Asegúrate de que tu celular esté transmitiendo video vía IP

Ajusta la ruta data_dir al directorio donde están tus imágenes.

Ejecuta el script para entrenar el modelo.

El modelo se guarda automáticamente.

Se inicia el reconocimiento en vivo desde la cámara del celular.

### Métricas
Precisión, recall y f1-score por clase.

Matriz de confusión visual.

Gráfico de precisión por época.

### Aplicaciones Educativas y Comunitarias
Talleres de IA inclusiva.

Proyectos de reconocimiento en espacios escolares o comunitarios.

Sensibilización sobre tecnología ética y accesible.

### Contribuciones
Este proyecto está abierto a mejoras, adaptaciones locales y propuestas educativas. Puedes contribuir con:

Nuevas clases o imágenes.

Mejoras en la arquitectura del modelo.

Adaptaciones para otros dispositivos o formatos.

### Licencia
Este proyecto se comparte bajo la licencia MIT. Puedes usarlo, modificarlo y distribuirlo libremente con fines educativos y comunitarios.

### Autor
Denilson Rivaldo Subile Lima 
PAUCCARA HUILLCA Nelson Luis 
SALAS CALSI Jorge Luis 
LEON QUISPE Cristhian Hemerson 
GUEVARA GRANDEZ Guido Gabriel 
-Cusco, Perú Promotores de tecnología educativa, inclusión y conciencia ambiental
