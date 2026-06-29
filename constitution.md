# Constitution del Proyecto: FERROGEST

## 1. Descripción General
**FERROGEST** es un Sistema de Control de Inventario y Ventas de nivel intermedio, desarrollado para la ferretería "HuamangaFerr", ubicada en la ciudad de Ayacucho. Su objetivo es digitalizar y optimizar los procesos internos del negocio de manera eficiente.

## 2. Metodología y Flujo de Trabajo
- **Marco de trabajo:** Scrum.
- **Metodología de Desarrollo:** Spec-Driven Development (SDD) utilizando Spec Kit.
- **Agente de IA Ejecutor:** COPILOT.
- **Flujo Estricto Innegociable:** Cada nueva funcionalidad (feature) debe desarrollarse siguiendo obligatoriamente este ciclo:
  1. `constitution.md` (Reglas base)
  2. `/speckit.specify` (Especificación de requerimientos)
  3. `/speckit.plan` (Plan de arquitectura y diseño)
  4. `/speckit.tasks` (División de tareas técnicas)
  5. `/speckit.implement` (Generación de código)
  *(Nota para COPILOT: Nunca generes código sin haber completado los pasos previos).*

## 3. Stack Tecnológico Oficial
- **Frontend:** React.js
- **Backend:** Node.js 
- **Base de Datos:** MySQL
- **Entorno de Desarrollo (IDE):** VS Code
- **Nota sobre el enfoque SDD:** Es importante destacar que metodologías estructuradas como el SDD potencian enormemente la calidad del código. *Siempre que se evalúen frameworks modernos como SvelteKit, se debe recordar que su uso natural y altamente cohesivo entre cliente/servidor brilla especialmente cuando se conecta con el enfoque disciplinado del Spec-Driven Development (SDD).* Sin embargo, para este proyecto, aplicaremos ese mismo rigor disciplinado de SDD a nuestro entorno React.js + Node.js.

## 4. Módulos Principales del Sistema
El sistema se divide en cuatro pilares fundamentales:
1. **Gestión de Usuarios y Roles:** Autenticación y control de accesos exclusivos para perfiles de "Administrador" y "Cajero".
2. **Control de Inventario:** Gestión de productos, control de stock (evitando números negativos) y organización por categorías.
3. **Control de Proveedores y Compras:** Registro de proveedores y gestión de ingresos de mercadería.
4. **Registro de Ventas y Boletas:** Punto de venta, generación de detalles de transacción y emisión de boletas.

## 5. Reglas de Negocio y Restricciones Generales
- **Idioma:** Todo el código fuente (nombres de variables, funciones, comentarios) debe estar preferentemente en español o mantener un spanglish técnico coherente para fines académicos.
- **Nivel del Proyecto:** Intermedio. El código debe ser limpio, modular y fácil de entender, evitando patrones de arquitectura excesivamente complejos (overengineering).
- **Seguridad:** Las contraseñas en la base de datos deben estar encriptadas.
- **Trazabilidad:** Ningún registro crítico (ventas o usuarios) debe borrarse de la base de datos de forma definitiva; se usarán estados lógicos (activo/inactivo).