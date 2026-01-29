# PARTE 1
Mapa mental
<img width="921" height="502" alt="image" src="https://github.com/user-attachments/assets/748639c8-1421-4e18-bf4f-698297ed9278" />

# PARTE 2
# Reporte de Investigación: Cal.com

Esta investigación analiza el stack tecnológico de **Cal.com**, una plataforma de agendamiento de código abierto (Open Source). La información fue recopilada mediante el análisis de su repositorio público en GitHub y documentación técnica.

## 1. Entorno de Edición (IDE)
Para trabajar en este proyecto basado en React y TypeScript, el estándar indiscutible es:
- **Editor:** VS Code (Visual Studio Code).
- **Extensiones clave detectadas:**
  - **ESLint & Prettier:** Para mantener el formato del código y evitar errores.
  - **Prisma:** Necesaria para manejar su base de datos.
  - **Tailwind CSS IntelliSense:** Para el autocompletado de estilos.

<img width="295" height="199" alt="image" src="https://github.com/user-attachments/assets/e2d7aa28-af30-4a00-bf15-c75d1572e05d" />


## 2. Ecosistema de Navegación
Debido a la naturaleza moderna de la aplicación, el equipo de desarrollo prioriza motores basados en Chromium:
- **Navegador Principal:** Google Chrome (Para uso de DevTools y auditorías Lighthouse).
- **Nota:** Al ser una herramienta de productividad, el equipo asegura compatibilidad con navegadores modernos como **Arc Browser**.
<img width="295" height="241" alt="image" src="https://github.com/user-attachments/assets/7f0522cf-3cf0-4d39-86c5-37e484db502d" />

## 3. Gestión de Versiones
Cal.com mantiene un flujo de trabajo transparente y público:
- **Sistema de Control:** Git.
- **Plataforma de Alojamiento:** **GitHub**.
- **Estrategia de Repositorio:** Utilizan un **Monorepo** gestionado con una herramienta llamada **Turborepo** (para acelerar el trabajo en equipos grandes).

<img width="295" height="156" alt="image" src="https://github.com/user-attachments/assets/37dd2b84-d18d-41e5-98ff-6b0c26cb04c3" />

## 4. Diseño UI/UX
La interfaz de usuario es crítica para esta empresa. Según su documentación oficial (`design.cal.com`):
- **Herramienta de Prototipado:** **Figma**.
- **Metodología:** Utilizan Figma como su "Fuente de la Verdad" (Source of Truth) para todos los componentes visuales antes de pasar a código.
- 
<img width="295" height="249" alt="image" src="https://github.com/user-attachments/assets/e2d9715d-a983-4b2c-bf84-530b6b589cc4" />

## 5. Lenguajes y Herramientas Base
El stack técnico es conocido como el "T3 Stack" (Tecnologías de alto rendimiento):
- **Lenguaje Principal:** **TypeScript** (Tipado estricto para seguridad).
- **Framework Web:** **Next.js** (React).
- **Estilos:** **Tailwind CSS** (No usan hojas de estilo tradicionales).
- **Base de Datos:** Gestionada con **Prisma** (ORM).
- **Gestor de Paquetes:** **Yarn**.
