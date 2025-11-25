# Pediorienta App – Documentación Oficial

Bienvenido al Wiki oficial de **Pediorienta App**, un MVP desarrollado como parte del **Third Term Project 2025**.  
La aplicación está orientada a ofrecer a las familias contenido educativo confiable, herramientas de acompañamiento en salud infantil y una comunicación más eficiente con profesionales en pediatría.

Este Wiki consolida toda la documentación técnica, funcional y estratégica del MVP.

---

## Contenido del Wiki
- [Definición del Proyecto](#definición-del-proyecto)
- [Objetivo del MVP](#objetivo-del-mvp)
- [Criterios de Éxito](#criterios-de-éxito)
- [User Stories](#user-stories)
- [Requerimientos](#requerimientos)
- [Restricciones y Riesgos](#restricciones-y-riesgos)
- [Diseño UX/UI](#diseño-uxui)
- [Arquitectura y Desarrollo](#arquitectura-y-desarrollo)
- [Pruebas con Usuarios](#pruebas-con-usuarios)
- [Pitch y Modelo de Negocio](#pitch-y-modelo-de-negocio)

---

# Definición del Proyecto

**Pediorienta App** es un MVP móvil diseñado para apoyar a las familias en la educación en salud infantil, la comprensión del desarrollo de sus hijos y la comunicación con profesionales pediátricos.  
De igual forma, proporciona a los pediatras una plataforma eficiente para la publicación de contenido, comunicación con usuarios y automatización de respuestas.

---

# Objetivo del MVP

Desarrollar una aplicación funcional que permita:

## Para familias
- Acceder a contenido educativo verificado.
- Recibir recomendaciones personalizadas según la edad del niño.
- Resolver dudas médicas comunes a través de un sistema asistido por IA.
- Llevar un seguimiento básico del crecimiento y desarrollo.
- Consultar artículos organizados por categorías.

## Para pediatras
- Publicar, editar y eliminar artículos educativos.
- Comunicarse con usuarios de forma centralizada.
- Automatizar respuestas frecuentes a través de herramientas internas.
- Gestionar contenido en tiempo real desde la misma aplicación.

---

# Criterios de Éxito

| Criterio | Descripción |
|---------|-------------|
| Funcionalidad básica | Los usuarios pueden registrarse, iniciar sesión y navegar artículos. |
| Publicación médica | Los pediatras pueden crear, modificar y eliminar artículos. |
| Notificaciones | Los usuarios reciben alertas por nuevos artículos y mensajes. |
| Seguimiento básico | Los padres pueden registrar información y ver recomendaciones. |
| Estabilidad | La app funciona sin errores críticos y sincroniza datos en tiempo real. |

---

# User Stories

## Familias
- Como padre, quiero consultar artículos confiables para entender mejor la salud de mi hijo.
- Como padre, quiero recibir recomendaciones basadas en la edad del niño.
- Como padre, quiero resolver dudas mediante un asistente de IA en la app.

## Pediatras
- Como pediatra, quiero publicar artículos desde la aplicación.
- Como pediatra, quiero enviar notificaciones sobre nuevo contenido.
- Como pediatra, quiero automatizar respuestas frecuentes a las preguntas de usuarios.

---

# Requerimientos

## Requerimientos funcionales
- Autenticación con Firebase (correo y contraseña).
- Gestión completa de artículos (crear, editar y eliminar).
- Comunicación básica por chat entre usuarios y pediatras.
- Notificaciones locales para artículos nuevos y mensajes.
- Recomendaciones automáticas según edad.
- Renderizado de contenido utilizando Markdown.

## Requerimientos no funcionales
- Funcionamiento parcial sin conexión.
- Arquitectura modular y escalable para mantenimiento.

---

# Restricciones y Riesgos

| Tipo | Descripción |
|------|-------------|
| Técnica | Dependencia de Firebase para autenticación y base de datos. |
| Privacidad | Manejo de información sensible relacionada con menores de edad. |
| Operativa | Alcance limitado debido a tiempos académicos. |
| Legal | Requerirá regulaciones específicas si se escala hacia telemedicina. |

---

# Diseño UX/UI

El diseño se desarrolló bajo los principios:
- Mobile-first
- Interfaz clara y orientada a familias
- Uso de colores suaves y tipografía legible
- Jerarquía visual para priorizar contenido educativo
- Flujos simples de navegación

Las pantallas principales incluyen:
- Inicio y registro
- Listado y vista de artículos
- Chat con pediatra
- Panel de recomendaciones por edad
- Opciones de usuario

---

# Arquitectura y Desarrollo

La aplicación se implementó con tecnologías modernas:

**Frontend móvil:**  
- React Native (Expo)
- Componentes reutilizables
- Hooks para manejo de estado

**Backend y Servicios:**  
- Firebase Authentication  
- Firestore Database  
- Firebase Storage  
- Generative AI para respuestas asistidas  
- Expo Notifications para alertas locales

**Características del desarrollo:**  
- Modularización por pantallas y servicios  
- Sincronización en tiempo real  
- Persistencia de sesión con AsyncStorage  

---

# Pruebas con Usuarios

Se realizaron pruebas con:
- Padres y madres estudiantes
- Profesores expertos en pediatría
- Usuarios sin experiencia previa con apps de salud

Se evaluó:
- Facilidad de navegación
- Claridad del contenido
- Funcionamiento del chat y notificaciones
- Utilidad de las recomendaciones automáticas

Resultados preliminares:
- Los usuarios valoran la claridad del contenido
- Interés alto en seguir usando la app
- Sugerencias: ampliar categorías y mejorar filtros

---

# Pitch y Modelo de Negocio

El modelo planteado considera:
- Acceso gratuito para familias
- Planes pagos para pediatras o clínicas
- Publicación de contenido validado patrocinado
- Posible expansión a telemedicina y expedientes digitales

El MVP se diseñó para demostrar viabilidad técnica y funcional, dejando bases sólidas para futuras iteraciones.

---


