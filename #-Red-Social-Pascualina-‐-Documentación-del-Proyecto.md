Bienvenido a la Wiki oficial del proyecto de aula para la asignatura **Base de Datos I (SD1006)** de la **Institución Universitaria Pascual Bravo**.

---

## 1. Descripción Detallada del Sistema

La **Red Social Pascualina** está diseñada sobre un modelo relacional normalizado que garantiza la integridad, consistencia y escalabilidad de la información. El sistema integra módulos sociales, académicos y transaccionales para centralizar la actividad universitaria a través de los siguientes componentes:

* **Gestión de Usuarios, Autenticación y Roles:** 
  Administra el acceso a la plataforma mediante perfiles verificados de estudiantes, docentes y egresados. Cada usuario está asociado a un rol institucional específico que determina sus permisos de navegación, publicación y uso de herramientas dentro de la red.

* **Módulo de Publicaciones y Muro Académico:** 
  Permite a los usuarios generar contenidos (noticias, eventos, anuncios de estudio) y gestionar la visibilidad de los mismos. Incluye tablas dedicadas para registrar interacciones en tiempo real como comentarios, respuestas e hilos de conversación.

* **Conexiones y Red de Contactos:** 
  Maneja el grafo de interacciones entre miembros de la comunidad a través de estados de solicitud (pendiente, aceptada, rechazada), facilitando el trabajo colaborativo entre compañeros de distintos semestres y facultades.

* **Módulo Transaccional (`solicitud_servicio`):** 
  Constituye el núcleo operativo para la gestión de trámites y servicios internos. Modela el flujo completo de solicitudes de tutorías, monitorías académicas y soporte técnico, almacenando datos como usuario solicitante, prestador del servicio, tipo de solicitud, fechas de estado y trazabilidad del trámite.

* **Trazabilidad, Notificaciones y Auditoría:** 
  Mantiene un registro de eventos clave dentro de la base de datos para notificar interacciones a los usuarios y permitir futuras consultas analíticas sobre el uso y rendimiento de la plataforma.

---

## 2. Descripción del Caso de Estudio

De acuerdo con las necesidades de la Institución Universitaria Pascual Bravo, se requiere desarrollar la Red Social Pascualina, una plataforma orientada a fomentar la interacción entre los diferentes miembros relacionados con la institución junto con los interesados en conocer sus avances, entorno social y actividades. Esta plataforma serviría no solo como un medio de información, sino también como un intermediario entre sus miembros, permitiéndoles crear relaciones, realizar ventas, participar en grupos de interés, ofrecer y solicitar servicios, organizar y asistir a eventos, entre otras actividades.  La problemática principal de este proyecto reside en diseñar un modelo de base de datos relacional capaz de administrar y gestionar de manera óptima la información generada en la plataforma, evitando la redundancia de datos y estableciendo de manera correcta las entidades, sus atributos y las relaciones entre ellas. Todo esto con el fin de garantizar el buen uso de la información, además de permitir un alto rendimiento y evitar inconsistencias


---

## 3. Integrante de grupo

| Tomás Acuña Alzate | Santiago Mejía Torres | Samuel Pérez Jaramillo | Samuel Moreno Salazar |
| :---: | :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/AcunaT200/Red-Social-Pascualina/main/assets/Tomas.jpeg" width="120" alt="Tomás Acuña"/> | <img src="https://raw.githubusercontent.com/AcunaT200/Red-Social-Pascualina/main/assets/Santi.jpeg" width="120" alt="Santiago Mejía"/> | <img src="https://raw.githubusercontent.com/AcunaT200/Red-Social-Pascualina/main/assets/SamuelP.jpeg" width="120" alt="Samuel Pérez"/> | <img src="https://raw.githubusercontent.com/AcunaT200/Red-Social-Pascualina/main/assets/SamuelM.jpeg" width="120" alt="Samuel Moreno"/> |

