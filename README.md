# 🏥 Chatbot de Salud - Laboratorio Rasa

Asistente virtual inteligente desarrollado con **Rasa Framework** diseñado para la gestión y agendamiento de citas médicas. El bot es capaz de entender intenciones en español, identificar especialidades médicas y guiar al usuario a través de un flujo de reserva conversacional.

## 🚀 Características
- **NLU en Español:** Entiende saludos, despedidas, afirmaciones y solicitudes de citas.
- **Gestión de Entidades:** Identifica especialidades como Medicina General, Odontología y Pediatría.
- **Memoria (Slots):** El bot recuerda la especialidad elegida por el paciente durante la conversación.
- **Arquitectura Robusta:** Flujos definidos mediante historias y reglas para respuestas consistentes.

---

## 🛠️ Requisitos e Instalación

Para ejecutar este proyecto en otro computador, sigue estos pasos:

1. **Clonar el repositorio:**
   ```bash
   git clone [https://github.com/jnocuac-byte/ChatbotRasaPy.git](https://github.com/jnocuac-byte/ChatbotRasaPy.git)
   cd ChatbotRasaPy
   ```

2. **Crear y activar un entorno virtual:**
  ```bash
  python -m venv .venv
  ```

# En Windows:
  ```bash
  Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process -Force .\.venv\Scripts\Activate.ps1
  ```

# En Linux:
  ```bash
  source venv/bin/activate
  ```

3. **Instalar dependencias:**
  ```bash
  pip install -r requirements.txt
  ```

6. **Uso del Chatbot**
  ```bash
  rasa train
  rasa shell
  ```

## 📂 Estructura del Proyecto
- data/nlu.yml: Datos de entrenamiento para el entendimiento del lenguaje.

- data/stories.yml: Ejemplos de flujos de conversación.

- domain.yml: Configuración global (intenciones, respuestas y memoria).

- config.yml: Configuración del pipeline de Machine Learning.

- requirements.txt: Librerías necesarias para el funcionamiento.

**Desarrollado como parte del laboratorio de Inteligencia Artificial.**
