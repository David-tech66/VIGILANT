# VIGILANT v2.0 - Sistema Inteligente de Monitoreo Preventivo de Somnolencia con IA

**Versión:** 2.0 (Versión Final)  
**Programa:** Ingeniería de Software con Inteligencia Artificial  
**Desarrolladores:** Aaron Prado Ramirez (`David-tech66`), Victor y Jhon  

---

## 1. Visión General del Proyecto

**VIGILANT v2.0** es un sistema de visión artificial e Inteligencia Artificial local diseñado para monitorear e identificar señales tempranas y críticas de fatiga en un conductor en tiempo real.

El proyecto resuelve un problema fundamental: **los detectores basados en un solo fotograma o únicamente en geometría generan demasiadas falsas alarmas ante parpadeos, cambios de luz o giros de cabeza.** VIGILANT v2.0 soluciona esto combinando una **Red Neuronal Convolucional (CNN)** con seguimiento facial de 468 puntos y una lógica temporal con suavizado exponencial (EMA), histéresis y ventanas de persistencia.

### 1.1 Naturaleza del Sistema (Contexto Industrial & Prototipo)
- **Contexto Industrial:** Conceptualmente, VIGILANT se modela como un dispositivo **Aftermarket (Retrofit)**. Opera como un módulo independiente (tipo *dashcam*) con procesamiento 100% local (*offline*), sin depender de conexión a internet en carretera ni integrarse al sistema electrónico nativo del vehículo.
- **Prototipo:** Aplicación de escritorio nativa en **Windows** desarrollada en Python y PySide6, diseñada para operar en tiempo real (~30 FPS) sobre hardware estándar (laptop o mini-PC + cámara web USB).

---

## 2. Stack Tecnológico y Entorno de Desarrollo

- **IDE Oficial:** **Visual Studio Code (VS Code)** con las extensiones de *Python* y *Pylance*.
- **Lenguaje:** Python **3.10** (ejecutado bajo entorno virtual `venv`).
- **Visión y Captura:** OpenCV (`opencv-python`) para captura de video, normalización de resolución y renderizado de telemetría.
- **Visión Facial (Modelo 1):** MediaPipe (`mediapipe==0.10.21` Face Mesh) para la extracción en tiempo real de **468 landmarks faciales** optimizados para CPU.
- **Clasificación Ocular IA (Modelo 2):** Red Neuronal Convolucional (**CNN**) exportada a formato **ONNX** y ejecutada mediante `onnxruntime` (entrenada con ~85,000 imágenes de ojos abiertos y cerrados, con ~94% de precisión general y ~97% sin lentes).
- **Cálculo Numérico:** NumPy (`numpy`) para operaciones vectoriales, suavizado EMA y estimación geométrica.
- **Frontend / UI:** PySide6 (`PySide6`) para la interfaz gráfica multiproceso, semáforo de estados, osciloscopio ocular en vivo y panel de reportes.
- **Persistencia y Exportación:** Base de datos local y exportación directa de registros de incidentes a formato **CSV (Excel)**.
- **Control de Versiones:** Git y GitHub.

---

## 3. Arquitectura del Software

El sistema utiliza una **Arquitectura Desacoplada en Capas** con concurrencia (`QThread`) bajo el patrón Productor-Consumidor, garantizando que la inferencia de ambos modelos de IA no bloquee la interfaz de usuario:

```text
VIGILANT-v2.0/
├── main.py                         # Punto de entrada de la aplicación PySide6
├── requirements.txt                # Dependencias del entorno virtual
├── models/                         # Modelo CNN entrenado en formato ONNX
├── assets/                         # Iconos, alertas de voz (preventiva/crítica) y sirena
└── src/
    ├── ai/
    │   └── eye_classifier.py       # Inferencia CNN ONNX para probabilidad de cierre ocular
    ├── analytics/
    │   ├── metrics.py              # Cálculo de EAR, MAR y estimación de pose (Pitch / Yaw)
    │   └── temporal_buffer.py      # DrowsinessAnalyzer: EMA, histéresis, calibración y estados
    ├── workers/
    │   └── video_worker.py         # Hilo QThread de captura, MediaPipe, IA y auto-fallback
    └── ui/
        └── main_window.py          # Interfaz gráfica (Inicio, Reportes, Configuración, Acerca de)