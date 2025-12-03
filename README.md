# 📅 WebApp de Agendamiento de Citas

Este proyecto es una aplicación web práctica para la gestión y reserva de citas. Fue desarrollada como parte del taller sobre **Agentes Inteligentes y Programación**, utilizando elementos prefabricados para un desarrollo ágil.

A diferencia de sistemas complejos, esta solución se ejecuta completamente en el navegador del cliente, utilizando `LocalStorage` para persistir los datos sin necesidad de bases de datos externas.

## 🚀 Características

- **Registro de Citas:** Formulario intuitivo para capturar nombre, servicio, fecha y hora.
- **Persistencia de Datos:** Las citas se guardan en el navegador; si cierras la pestaña y vuelves, tus citas siguen ahí.
- **Visualización Ordenada:** Tabla dinámica que muestra la agenda ordenada cronológicamente.
- **Gestión:** Opción para eliminar citas individuales o limpiar toda la agenda.
- **Interfaz Responsiva:** Se adapta a móviles y escritorio gracias a Bootstrap.

## 🛠️ Tecnologías Utilizadas

- **HTML5:** Estructura semántica de la aplicación.
- **Bootstrap 5 (Elementos Prefabricados):** Se utilizaron componentes listos para usar como:
  - `Navbar` para la cabecera.
  - `Cards` para contener los módulos.
  - `Forms` y `Inputs` estilizados.
  - `Badges` y `Tables` para la visualización de datos.
- **JavaScript (ES6):** Lógica del cliente para manipulación del DOM y gestión del `LocalStorage`.

## 📦 Instrucciones de Ejecución

Este proyecto es **Serverless** (sin servidor backend), por lo que ejecutarlo es extremadamente sencillo:

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/alfonso1410/App_Citas
   Abrir la aplicación:

Navega a la carpeta del proyecto.

Haz doble clic en el archivo index.html.

¡Listo! La aplicación se abrirá en tu navegador web predeterminado.

📝 Uso
Rellena los datos en el panel izquierdo ("Nueva Cita").

Haz clic en Agendar Cita.

Verás la reserva reflejada inmediatamente en la tabla de la derecha.