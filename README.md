# Pasión Fiubalera — Gestión de Ligas y Equipos de Fútbol

Aplicación web *full-stack* desarrollada en equipo que permite explorar las 5 principales ligas de fútbol del mundo, consultar sus clubes y administrar planteles completos (alta, baja y modificación de jugadores) conectados a una base de datos relacional.

* **Autor (Frontend):** Fabricio Valentin Egidi Blunda ([LinkedIn](https://www.linkedin.com/in/fabricio-valent%C3%ADn-egidi-blunda/))

---

## Tecnologías Utilizadas

* **Frontend:** HTML5, CSS3, JavaScript (consumo de API REST mediante `fetch`).
* **Backend:** Python, Flask.
* **Base de Datos:** PostgreSQL (SQLAlchemy) (operaciones CRUD completas sobre ligas, equipos y jugadores).

---

## Funcionalidades Principales

* **Exploración por ligas y clubes:** Navegación estructurada por las 5 grandes ligas europeas y visualización dinámica de los planteles de cada equipo.
* **Gestión de jugadores (CRUD):** Creación, edición y eliminación de jugadores en tiempo real con persistencia en base de datos.
* **Arquitectura cliente-servidor:** Comunicación desacoplada entre el frontend estático y la API desarrollada en Flask.

---

## Mi Rol en el Proyecto (Frontend)

* Diseño y maquetación de la interfaz de usuario, vistas de ligas, tarjetas de equipos y formularios de gestión de jugadores.
* Implementación de la lógica del lado del cliente en JavaScript para consumir los *endpoints* del backend en Flask y actualizar dinámicamente el DOM sin recargar la página.

---

## Instalación y Ejecución Local

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/fabri261/Pagina-pasionFiubalera.git
   cd Pagina-pasionFiubalera
   ```

2. **Crear entorno virtual e instalar dependencias:**
   ```bash
   python3 -m venv venv
   source venv/bin/activate   # En Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Iniciar el servidor backend (Flask) y el servidor web local:**
   En una terminal, levanta la API:
   ```bash
   python main.py
   ```
   En una segunda terminal, levanta el frontend:
   ```bash
   python -m http.server
   ```

---

## Equipo de Desarrollo

* **Fabricio Egidi Blunda** — Desarrollo Frontend
* **Tomas Goncalves Rei**
* **Carola Sciaini**
