# Winepick QR — Documento de Proyecto  
_Trabajo Final Integrador – Tecnicatura Universitaria en Programación (UTN)_

---

## Enlaces rápidos

- [1. Presentación general del proyecto](#1-presentación-general-del-proyecto)
- [2. Contexto académico y propósito del documento](#2-contexto-académico-y-propósito-del-documento)
- [3. Visión, problema y oportunidad](#3-visión-problema-y-oportunidad)
  - [3.1 Problema detectado en la vinoteca](#31-problema-detectado-en-la-vinoteca)
  - [3.2 Oportunidad y enfoque de Winepick QR](#32-oportunidad-y-enfoque-de-winepick-qr)
- [4. Objetivos del proyecto](#4-objetivos-del-proyecto)
  - [4.1 Objetivo general](#41-objetivo-general)
  - [4.2 Objetivos específicos](#42-objetivos-específicos)
- [5. Alcance del MVP](#5-alcance-del-mvp)
  - [5.1 Funcionalidades incluidas](#51-funcionalidades-incluidas)
  - [5.2 Fuera de alcance](#52-fuera-de-alcance)
  - [5.3 Supuestos de trabajo](#53-supuestos-de-trabajo)
  - [5.4 Restricciones](#54-restricciones)
- [6. Stakeholders y usuarios](#6-stakeholders-y-usuarios)
- [7. Requerimientos y backlog (visión general)](#7-requerimientos-y-backlog-visión-general)
- [8. Diseño funcional](#8-diseño-funcional)
  - [8.1 Flujo del cliente en la vinoteca](#81-flujo-del-cliente-en-la-vinoteca)
  - [8.2 Flujo del personal de la vinoteca](#82-flujo-del-personal-de-la-vinoteca)
  - [8.3 Casos de uso principales](#83-casos-de-uso-principales)
- [9. Diseño técnico](#9-diseño-técnico)
  - [9.1 Arquitectura general](#91-arquitectura-general)
  - [9.2 Stack tecnológico y herramientas](#92-stack-tecnológico-y-herramientas)
  - [9.3 Consideraciones de diseño](#93-consideraciones-de-diseño)
- [10. Plan de trabajo y cronograma](#10-plan-de-trabajo-y-cronograma)
- [11. Estrategia de calidad y pruebas](#11-estrategia-de-calidad-y-pruebas)
- [12. Gestión de riesgos](#12-gestión-de-riesgos)
- [13. Plan de despliegue y operación](#13-plan-de-despliegue-y-operación)
- [14. Entregables y evidencias ruta-base](#14-entregables-y-evidencias-ruta-base)
- [15. Conclusiones y trabajo futuro](#15-conclusiones-y-trabajo-futuro)

---

## 1. Presentación general del proyecto

**Winepick QR** es una aplicación web progresiva (**PWA**) pensada específicamente para una **vinoteca**. El objetivo es acompañar al cliente en la **góndola o frente a la botella**, permitiéndole escanear un **código QR** y ver en pantalla destacadamente el **precio final** y las **promociones vigentes** del producto.  

Cuando el cliente no tiene no puede usar la funcion QR, también puede **buscar por texto** (nombre del vino, bodega o varietal) y acceder a la misma información.  

El sistema incluye además un **panel de administración para la vinoteca**, desde donde el personal autorizado mantiene actualizado el catálogo de productos, las promociones y puede consultar **métricas básicas** como el producto más escaneado.

Este documento está redactado como **documento base de proyecto**, alineado con la **Ruta Base de Proyecto – Tecnicatura Universitaria en Programación (UTN)**.

---

## 2. Contexto académico y propósito del documento

Winepick QR se desarrolla como **Trabajo Final Integrador (TFI)** de la Tecnicatura Universitaria en Programación.  

A través de este proyecto se busca demostrar:

- Capacidad para **relevar un problema real** en un contexto comercial (vinoteca).
- Diseño de una **solución de software viable** y acotada a un **MVP**.
- Aplicación de conceptos de **análisis, diseño funcional, diseño técnico, programación, pruebas y despliegue**.
- Uso de la **Ruta Base de Proyecto** como marco para ordenar el trabajo y las evidencias.

El propósito de este README es dejar un registro **claro, coherente y profesional** del proyecto desde el punto de vista de la **gestión y la ingeniería de software**, complementando al README de producto que explica cómo usar la PWA en la vinoteca.

---

## 3. Visión, problema y oportunidad

### 3.1 Problema detectado en la vinoteca

En una vinoteca, el momento clave de decisión ocurre frente a la **góndola** o junto a la **botella**. Allí suelen aparecer varios problemas:

- La cartelería no siempre refleja el **precio final** (precio base + impuestos + descuentos).
- Hay **promociones vigentes** (2x1, descuentos por combo, día de la festivo, etc.) difíciles de entender rápidamente.
- El cliente tiene que acercarse a caja o preguntar al personal para confirmar el importe, generando **filas y pérdida de tiempo**.
- En contextos de alto volumen (fechas especiales, ofertas) el personal no siempre puede responder con la velocidad necesaria.

Todo esto genera **dudas en la góndola**, frena decisiones de compra y deteriora la experiencia tanto del cliente como del personal de la vinoteca.

### 3.2 Oportunidad y enfoque de Winepick QR

El uso generalizado de **smartphones** y la familiaridad con los **códigos QR** abren una oportunidad clara:

- Cada botella o sector de góndola puede tener un QR que apunte a la ficha digital del producto.
- El cliente, de manera **autónoma**, escanea y ve en segundos el **precio final que pagaría en caja** y la **promo que se le aplica**.
- El personal de la vinoteca puede actualizar precios y promociones desde un **panel web**, sin reimprimir carteles ni cambiar etiquetas.

**Winepick QR** se posiciona entonces como una PWA que:

- Mejora la **transparencia de precios**.
- Reduce la **fricción en el momento de compra**.
- Le da a la vinoteca una herramienta sencilla para **mantener su información al día**.

---

## 4. Objetivos del proyecto

### 4.1 Objetivo general

> Desarrollar un MVP funcional de una PWA para vinotecas que permita a los clientes escanear códigos QR o buscar por texto para consultar el precio final y las promociones vigentes de un vino, mientras el personal de la vinoteca gestiona el catálogo y las promos desde un panel de administración.

### 4.2 Objetivos específicos

- Implementar un **lector de códigos QR** integrado en la PWA.
- Incorporar una **búsqueda por texto** (nombre, bodega o varietal) como alternativa al QR.
- Desarrollar una **ficha de producto** clara con:
  - Datos básicos del vino.
  - Precio final.
  - Promoción vigente, si aplica.
- Construir un **panel de administración** para la vinoteca con:
  - CRUD de productos (crear, ver, editar, eliminar/desactivar).
  - Gestión de promociones vigentes.
  - Métrica básica: producto más escaneado.
  - Login de administrador.
- Diseñar la interfaz bajo un enfoque **en los dispositivos moviles**, optimizada para uso con una sola mano en la góndola.
- Documentar el proyecto siguiendo la **Ruta Base UTN**, incluyendo:
  - Requerimientos e historias de usuario.
  - Diseño funcional y técnico.
  - Plan de pruebas, riesgos y plan de despliegue.

---

## 5. Alcance del MVP

### 5.1 Funcionalidades incluidas

El MVP contempla las siguientes capacidades:

- **Para el cliente de la vinoteca:**
  - Lectura de códigos QR desde la PWA.
  - Búsqueda por texto (nombre, bodega o varietal).
  - Visualización de la **ficha del vino** con:
    - Nombre, bodega, varietal.
    - Precio final (lo que se paga en caja).
    - Promoción vigente (si corresponde).
    - Opcionalmente, foto y descripción breve del producto.
  - Interfaz mínima, clara y legible en celulares.

- **Para el personal de la vinoteca (administración):**
  - Panel de administración protegido mediante **login de administrador**.
  - CRUD de productos:
    - Crear vinos con sus datos y promo vigente.
    - Ver listado de productos con buscador simple.
    - Editar/actualizar productos (precio, promo, descripción, etc.).
    - Eliminar o desactivar un producto con confirmación.
  - Métrica básica: **producto más escaneado** en un período.

### 5.2 Fuera de alcance

Para mantener el enfoque en un MVP realista, se dejan explícitamente fuera de esta primera versión:

- Carrito de compras, checkout o pagos.
- Registro de cuentas para clientes finales.
- Gestión de stock físico, pedidos o logística.
- Reportes avanzados y dashboards complejos.
- Integraciones con otros sistemas (facturación, ERP, etc.).
- Multilenguaje completo (el foco inicial es español).

### 5.3 Supuestos de trabajo

- La vinoteca dispone de conexión a internet en el local.
- Los clientes cuentan con un dispositivo móvil con cámara y navegador moderno.
- El personal de la vinoteca puede acceder a una PC o notebook para usar el panel de administración.
- El hosting utilizado para el MVP es de complejidad baja o media (por ejemplo, servidor compartido con PHP y MySQL).

### 5.4 Restricciones

- El proyecto es desarrollado por un **equipo reducido** (en este caso, estudiantes), lo que condiciona el alcance.
- El tiempo está acotado al cronograma del TFI.
- Se prioriza la **simplicidad y estabilidad** por encima de funcionalidades avanzadas.

---

## 6. Stakeholders y usuarios

- **Dueño/a o responsable de la vinoteca**  
  Interesado en mejorar la atención, reducir dudas de precios y modernizar la experiencia de compra.

- **Personal de la vinoteca (administrador del sistema)**  
  Usa el panel de administración para mantener el catálogo y las promociones actualizadas.

- **Clientes de la vinoteca**  
  Escanean los QR o usan el buscador para confirmar el precio final y la promo vigente frente a la góndola.

- **Equipo docente / cátedra UTN**  
  Evalúa la calidad técnica, la organización del proyecto, su documentación y la correcta aplicación de la Ruta Base.

---

## 7. Requerimientos y backlog (visión general)

Los requerimientos se modelan en forma de **historias de usuario**, enfocadas en el valor para el cliente de la vinoteca y el personal.

Algunas historias clave del MVP:

- **HU-01 – Consulta por QR**  
  _Como cliente de la vinoteca, quiero escanear el código QR de la góndola o de la botella para ver el precio final y la promoción vigente de ese vino._

- **HU-02 – Búsqueda por texto**  
  _Como cliente de la vinoteca, quiero buscar un vino por nombre, bodega o varietal para encontrarlo aunque no tenga el QR a mano._

- **HU-03 – Ficha de producto**  
  _Como cliente de la vinoteca, quiero ver en una sola ficha los datos básicos del vino, el precio final y la promo vigente para tomar una decisión rápida en la góndola._

- **HU-04 – Gestión de catálogo**  
  _Como personal de la vinoteca, quiero poder crear, editar y desactivar productos para mantener actualizado el catálogo que ve el cliente._

- **HU-05 – Gestión de promociones**  
  _Como personal de la vinoteca, quiero asociar una promoción vigente a cada producto para que el precio final refleje correctamente lo que el cliente pagará en caja._

- **HU-06 – Login de administrador**  
  _Como personal autorizado, quiero acceder a un panel protegido por usuario y contraseña para administrar el catálogo sin que cualquier persona pueda modificarlo._

- **HU-07 – Métrica básica**  
  _Como responsable de la vinoteca, quiero ver cuál es el producto más escaneado para entender qué vinos generan más interés en la góndola._

El backlog detallado puede mantenerse en un tablero (Trello/GitHub Projects) siguiendo el esquema sugerido en la Ruta Base (Backlog → Ready → In Progress → QA → Done).

---

## 8. Diseño funcional

### 8.1 Flujo del cliente en la vinoteca

1. El cliente recorre la góndola de la vinoteca.
2. Encuentra un **código QR** en la góndola o en la botella.
3. Escanea el QR con su dispositivo móvil.
4. La PWA Winepick QR se abre y muestra la **ficha del vino** correspondiente:
   - Datos del producto.
   - Precio final.
   - Promoción vigente.
5. Si el QR no se lee correctamente, el cliente puede:
   - Ajustar distancia o iluminación, o
   - Usar el **buscador por texto** para encontrar el vino.
6. El cliente toma su decisión de compra con información clara y actualizada.

### 8.2 Flujo del personal de la vinoteca

1. El personal autorizado accede a la URL del **panel de administración**.
2. Inicia sesión con su **usuario y contraseña**.
3. Desde el panel puede:
   - Cargar nuevos productos (vinos).
   - Actualizar precios, promociones y descripciones.
   - Desactivar productos que ya no se venden.
   - Consultar la métrica básica del producto más escaneado.
4. A medida que cambia la lista de precios o las promociones, el personal actualiza el sistema.  
   Los **códigos QR no cambian**, solo apuntan a la ficha actualizada del producto.

### 8.3 Casos de uso principales

- **CU-01:** Escanear código QR y mostrar ficha de producto.  
- **CU-02:** Buscar producto por texto.  
- **CU-03:** Gestionar catálogo (ABM de productos).  
- **CU-04:** Gestionar promociones asociadas al producto.  
- **CU-05:** Autenticarse como administrador y cerrar sesión.  
- **CU-06:** Consultar métricas básicas (producto más escaneado).

---

## 9. Diseño técnico

### 9.1 Arquitectura general

Winepick QR adopta una arquitectura **web clásica cliente–servidor**:

- **Frontend (PWA):**
  - HTML5, CSS3 y JavaScript (vanilla) con **Bootstrap 5** para el diseño responsivo.
  - Lógica de lectura de QR y manejo de vistas.
  - Comportamiento tipo PWA (posibilidad de agregar a la pantalla de inicio, uso en modo “app”).

- **Backend (API REST):**
  - Implementado en **PHP 8.x** (puro).
  - Exposición de endpoints REST que devuelven datos en **JSON**:
    - Autenticación.
    - Gestión de productos.
    - Consulta de ficha de producto.
    - Registro de escaneos para métricas básicas.

- **Base de datos:**
  - Motor **MySQL**.
  - Tablas principales (esquema simplificado):
    - `productos` (vinos y productos relacionados).
    - `promociones` o campos asociados a promociones.
    - `usuarios` (administradores).
    - `escaneos` (para registrar estadísticas simples).

### 9.2 Stack tecnológico y herramientas

- **Frontend:** HTML5, CSS3, Bootstrap 5, JavaScript (sin frameworks).
- **Backend:** PHP 8.x.
- **Base de datos:** MySQL.
- **Entorno de desarrollo:** XAMPP (Apache, PHP, MySQL).
- **Administración de base de datos:** phpMyAdmin.
- **Pruebas de API:** Postman.
- **Despliegue:** FTP (FileZilla) hacia el hosting de la vinoteca o entorno académico.

### 9.3 Consideraciones de diseño

- Enfoque **principal para los dispositivos moviles**, optimizado para pantallas pequeñas y uso simple e intuitivo.
- Interfaz limpia, sin elementos innecesarios que distraigan al cliente en la góndola.
- Separación clara entre:
  - Parte pública (consulta de productos).
  - Parte privada (panel de administración).
- Uso mínimo pero suficiente de sesiones y validaciones para proteger el panel.
- Manejo de errores centrado en mensajes claros (por ejemplo, problemas al leer el QR o falta de conexión).

---

## 10. Plan de trabajo y cronograma

El plan de trabajo se inspira en la **Ruta Base de Proyecto** y se adapta al contexto de un TFI individual o de equipo reducido:

1. **Kickoff y descubrimiento**
   - Relevamiento del contexto de la vinoteca.
   - Definición del problema (“dudas en la góndola sobre precio final y promos”).
   - Aterrizaje inicial del alcance del MVP.

2. **Diseño funcional**
   - Redacción de historias de usuario.
   - Identificación de casos de uso y flujos principales (cliente y personal).
   - Bocetos de pantallas clave (lector QR, ficha de producto, panel de administración).

3. **Diseño técnico**
   - Elección del stack (PHP + MySQL + PWA con Bootstrap).
   - Diseño del modelo de datos.
   - Definición de la estructura de la API y rutas principales.

4. **Construcción iterativa del MVP**
   - Iteración 1: lector QR + ficha básica de producto.
   - Iteración 2: búsqueda por texto + ajustes de interfaz.
   - Iteración 3: panel de administración (CRUD + login).
   - Iteración 4: métricas básicas y pulido general.

5. **Pruebas y ajustes**
   - Pruebas funcionales de los flujos clave.
   - Pruebas de usabilidad en dispositivos reales.
   - Corrección de errores.

6. **Despliegue y presentación**
   - Deploy en hosting de prueba o entorno académico.
   - Preparación de demo funcional.
   - Entrega del TFI con la documentación correspondiente.

---

## 11. Estrategia de calidad y pruebas

La calidad del MVP se aborda desde varios frentes:

- **Pruebas funcionales manuales:**
  - Escaneo de distintos QR y verificación de que se muestra la ficha correcta.
  - Búsquedas por nombre, bodega y varietal.
  - Alta, edición y desactivación de productos.
  - Login y logout del panel de administración.

- **Pruebas de usabilidad:**
  - Navegación en dispositivos móviles reales.
  - Legibilidad de fuentes y botones.
  - Claridad de los mensajes de error.

- **Pruebas de compatibilidad:**
  - Ensayos en navegadores modernos (Chrome/Android, Safari/iOS, navegador de escritorio).

Como ejemplo de criterio de aceptación (para HU-01):

- **Dado** un cliente en la góndola con un código QR válido,  
- **Cuando** escanea el QR con su dispositivo,  
- **Entonces** ve en la PWA la ficha del vino correspondiente, con el precio final y la promoción vigente sin errores visibles.

---

## 12. Gestión de riesgos

Algunos riesgos identificados para el proyecto:

- **Riesgo de tiempo insuficiente**  
  Si se intenta abarcar demasiadas funcionalidades, se puede comprometer la estabilidad del MVP.  
  _Mitigación:_ limitar el alcance a lo definido y diferir mejoras avanzadas a versiones futuras.

- **Riesgo técnico en el despliegue**  
  Problemas de configuración en el hosting (PHP/MySQL) o en permisos de archivos.  
  _Mitigación:_ probar el despliegue con anticipación y documentar la configuración.

- **Riesgo de conectividad en el local**  
  Si el cliente no tiene conexión en su dispositivo, no podrá consultar la ficha.  
  _Mitigación:_ mostrar mensajes claros cuando no haya conexión y permitir reintentar.

- **Riesgo de datos desactualizados**  
  Si el personal no actualiza precios o promos, la información que ve el cliente puede estar desfasada.  
  _Mitigación:_ diseñar el panel de administración simple e incentivar su uso habitual.

---

## 13. Plan de despliegue y operación

Para el MVP se contempla:

- **Entorno de desarrollo local:**
  - XAMPP como entorno integrado.
  - Base de datos local para pruebas.
  - PWA servida desde Apache local.

- **Entorno de demo / producción académica:**
  - Hosting con soporte para PHP 8.x y MySQL.
  - Subida de archivos por FTP.
  - Importación del esquema de base de datos y datos iniciales.
  - Verificación de los flujos:
    - Acceso a la PWA.
    - Lector QR y búsqueda por texto.
    - Panel de administración y login.
    - Consulta de métricas básicas.

En la **vinoteca**, el despliegue práctico implica:

- Imprimir códigos QR y colocarlos en góndolas o botellas.
- Explicar brevemente al personal cómo usar el panel de administración.
- Eventualmente, mostrar cartelería que invite al cliente a escanear los QR.

---

## 14. Entregables y evidencias ruta-base

En términos de la Ruta Base de Proyecto, este trabajo genera:

- Documento de visión y alcance (secciones 1 a 5).
- Backlog y requerimientos (sección 7).
- Diseño funcional (sección 8).
- Diseño técnico (sección 9).
- Plan de trabajo (sección 10).
- Estrategia de pruebas (sección 11).
- Gestión de riesgos (sección 12).
- Plan de despliegue y operación (sección 13).
- Código fuente y README de producto (en el repositorio principal).
- Evidencias para la demo (capturas, video o acceso a la app desplegada).

---

## 15. Conclusiones y trabajo futuro

Winepick QR aborda un problema concreto de la **vinoteca**: la falta de claridad y agilidad en la consulta de precios finales y promociones en la góndola.  

El proyecto permite demostrar:

- Capacidad para **identificar una necesidad real** en un contexto comercial.
- Diseño e implementación de una **PWA** simple pero efectiva.
- Aplicación práctica de conocimientos de **programación web**, **bases de datos**, **arquitectura** y **gestión de proyectos**.
- Uso de la **Ruta Base UTN** como guía para ordenar el trabajo y la documentación.

Como líneas de mejora a futuro se identifican:

- Ampliar métricas (por ejemplo, productos más consultados por rango de fechas).
- Incorporar recomendaciones (“clientes que miraron este vino también miraron…”).
- Gestionar stock y alertas.
- Ofrecer un módulo de administración multi-sucursal para cadenas de vinotecas.
- Evolucionar a una PWA más completa con funcionalidades offline avanzadas.

Este documento, junto con el código fuente y el README de producto, busca dejar un registro sólido, coherente y profesional del Trabajo Final Integrador.
