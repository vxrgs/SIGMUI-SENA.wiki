# SRS Completo - Sistema Integral de Gestión de Movilidad Urbana Inteligente (SIGMUI)

**Programa:** ADSO – SENA  
**Versión:** 1.0  
**Proyecto Final:** Documento Oficial  
**Flujo de Trabajo:** GitHub  
**Año:** 2026  

---

## 1. Introducción
Este documento describe de manera detallada los requisitos, arquitectura, diseño y lineamientos técnicos del sistema **SIGMUI** (Sistema Integral de Gestión de Movilidad Urbana Inteligente).

---

## 2. Alcance del Sistema
Plataforma web/móvil e integración con WhatsApp para la gestión de parqueo regulado con reservas, pagos simulados y administración de zonas.

---

## 3. Arquitectura del Sistema

### 3.1 Arquitectura General: Diagrama de Arquitectura de Software (Modelo N-Capas)
El sistema SIGMUI se diseñará bajo principios de arquitectura en capas (modelo cliente-servidor de 3 capas lógicas), separación de responsabilidades y buenas prácticas de ingeniería de software.

#### Descripción de Capas:
1. **Capa de Presentación (Frontend):**
   * Aplicación Web/Móvil (`React` / `Angular`).
   * Interfaz de usuario.
   * Validaciones básicas.
   * Consumo de API REST.
2. **Capa de Lógica de Negocio (Backend):**
   * API REST.
   * Controladores y Servicios.
   * Middleware JWT.
   * Validaciones y Reglas de negocio.
3. **Capa de Persistencia:**
   * Base de datos relacional.
   * ORM.
   * Gestión de transacciones.

#### Justificación:
Esta arquitectura permite:
* Separación de responsabilidades.
* Escalabilidad futura.
* Mantenibilidad del código.
* Mayor seguridad.

---

### 3.2 Diagrama de Componentes
Describe los módulos principales del sistema.

#### Componentes Principales:
* Componente Frontend Web/Móvil
* Componente API Backend
* Componente Autenticación (JWT)
* Componente Gestión de Usuarios
* Componente Gestión de Vehículos
* Componente Gestión de Zonas
* Componente Pagos
* Componente Notificaciones
* Componente Dashboard Administrativo
* Base de Datos

---

### 3.3 Diagrama de Despliegue
El Diagrama de Despliegue describe la distribución física del sistema SIGMUI en la infraestructura tecnológica y cómo se comunican los nodos entre sí.

#### Nodos del Sistema:
1. **Cliente (Navegador Web/Móvil):**
   * Ejecuta la aplicación frontend.
   * **Protocolo:** HTTPS | **Puerto:** 443
2. **Servidor Frontend:**
   * **Framework:** React / Angular
   * **Servidor Web:** Nginx
   * **Puertos:** 80 / 443
3. **Servidor Backend:**
   * API REST (`Node.js` / `Python`).
   * **Puertos:** 3000 / 5000
   * Desplegado en un contenedor Docker independiente.
4. **Servidor Base de Datos:**
   * `PostgreSQL` / `MySQL`.
   * **Puertos:** 5432 / 3306
   * Ubicado en una red interna privada.
5. **Servicios Externos:**
   * API Google Maps.
   * Simulador de Pasarela de Pagos.

#### Comunicación entre Nodos:
* **Cliente → Backend:** HTTPS (JSON)
* **Backend → Base de Datos:** TCP/IP interno
* **Backend → Servicios Externos:** HTTPS

#### Elementos Visuales del Diagrama:
* Nodos físicos (cajas).
* Contenedores Docker.
* Puertos y protocolos.
* Conexiones de red.

---

### 3.4 Diagrama de Clases

#### Métodos Principales por Clase:

* **Clase `Usuario`:**
  * `registrar()`: *Boolean*
  * `autenticar()`: *TokenJWT*
  * `actualizarPerfil()`: *Boolean*
  * **Atributo:** `contraseña`: *String*

* **Clase `Vehiculo`:**
  * `registrarVehiculo()`: *Boolean*
  * `validarPlaca()`: *Boolean*

* **Clase `Zona`:**
  * `consultarDisponibilidad()`: *Integer*
  * `actualizarCupos()`: *Boolean*

* **Clase `Reserva`:**
  * `crearReserva()`: *Boolean*
  * `calcularTiempo()`: *Integer*

* **Clase `Pago`:**
  * `procesarPago()`: *Boolean*
  * `generarComprobante()`: *String*

#### Tipos de Relaciones UML:
* `Usuario` tiene relación de **asociación** con `Vehiculo`.
* `Usuario` tiene relación de **asociación** con `Reserva`.
* `Reserva` tiene relación de **composición** con `Pago`.
* `Usuario` tiene relación de **agregación** con `Rol`.

---

### 3.5 Modelo Entidad Relación (MER)

#### Cardinalidades Exactas:
* `Usuario` **(1) — (N)** `Vehículo`
* `Zona` **(1) — (N)** `Reserva`
* `Reserva` **(1) — (1)** `Pago`

#### Claves Primarias y Foráneas:
* **Llaves Primarias:** Todas las entidades usan `UUID` como clave primaria.
* **Llaves Foráneas:**
  * `vehiculo.usuario_id` → `usuario.id`
  * `reserva.usuario_id` → `usuario.id`
  * `reserva.zona_id` → `zona.id`
  * `pago.reserva_id` → `reserva.id`

#### Restricciones de Integridad:
* `email` → `UNIQUE` y `NOT NULL`
* `placa` → `UNIQUE` y `NOT NULL`
* `cupos_disponibles` ≥ 0
* `monto` ≥ 0
* `estado_pago` → `ENUM ('Pendiente', 'Pagado', 'Cancelado')`

---

### 3.6 Diagrama de Contexto (C4 – Nivel 1)
Representa el sistema SIGMUI como una única unidad dentro de su entorno, mostrando los actores externos y los sistemas con los que interactúa.

#### Actores Externos y Sistemas:
* **Ciudadano**
* **Administrador**
* **Servicio de Mapas (API Google Maps)**
* **Simulador de Pasarela de Pagos**

#### Interacciones:
* **Ciudadano →** Consulta zonas y realiza pagos.
* **Administrador →** Gestiona zonas y visualiza métricas.
* **SIGMUI →** Consume API de mapas para geolocalización.
* **SIGMUI →** Simula transacciones de pago.

---

### 3.7 Diagramas de Secuencia (Procesos Críticos)

#### 1. Registro de Usuario
1. **Usuario** envía el formulario.
2. **Frontend** valida los campos.
3. **Backend** recibe la petición `POST /register`.
4. **Backend** verifica si el email es único.
5. **Base de Datos** responde la consulta.
6. **Backend** encripta la contraseña con `bcrypt`.
7. **Backend** guarda el usuario.
8. **Backend** responde con código HTTP `201 Created`.

#### 2. Autenticación JWT
*(Proceso obligatorio para el control de acceso y sesión).*

#### 3. Pago de Estancia
1. **Usuario** selecciona la zona.
2. **Frontend** envía solicitud `POST /reservar`.
3. **Backend** valida la disponibilidad de cupos.
4. **Backend** crea la reserva.
5. **Backend** genera el pago.
6. **Backend** actualiza los cupos y registra la transacción.
7. **Base de Datos** confirma la transacción.
8. **Backend** retorna respuesta exitosa HTTP `200 OK`.

---

## 4. Requisitos Funcionales

* **RF-01:** Registro de usuarios.
* **RF-02:** Autenticación JWT.
* **RF-03:** Gestión de zonas.
* **RF-04:** Reserva de cupos.
* **RF-05:** Pago simulado.
* **RF-06:** Panel administrativo.

---

## 5. Requisitos No Funcionales

### Seguridad
* Contraseñas encriptadas con **bcrypt**.
* Tokens **JWT** con expiración de 1 hora.
* Control de acceso basado en roles.

### Rendimiento
* Tiempo de respuesta menor a **3 segundos** bajo una carga de 50 usuarios concurrentes.

### Disponibilidad
* **95%** en entorno local.
* Manejo de errores HTTP estructurados.

### Usabilidad
* Interfaz responsive.
* Indicadores visuales de estado.

---

## 6. Modelo de Datos (Requerido)
Incluye diagrama Entidad-Relación estructurado con las siguientes entidades principales:
* `Usuario`
* `Zona`
* `Reserva`
* `Pago`
* `Rol`

---

## 7. Gestión del Proyecto
* **Metodología:** Scrum con sprints definidos.
* **Control de Versiones:** Uso obligatorio del flujo de trabajo **Git Flow**.

---

## 8. Entregables
* Código fuente.
* Documentación técnica.
* Video demostrativo.
* Diagramas del sistema.
* Manual técnico.

> ### ⚠️ Nota Académica Importante
> El proyecto **no será evaluado como completo** si no incluye:
> * Diagrama de Arquitectura
> * Diagrama de Componentes
> * Diagrama de Despliegue
> * Diagrama de Clases
> * Modelo Entidad-Relación
> * Diagrama de Contexto
> * Diagramas de Secuencia
>
> **Requisitos por diagrama:** Estar explicado, tener coherencia con el código fuente y coincidir exactamente con el modelo de datos implementado.

---

## 9. Historias de Usuario (Backlog Mínimo)

* **HU-01:** Registro de Usuario
* **HU-02:** Inicio de Sesión (Login Seguro)
* **HU-03:** Gestión de Vehículos
* **HU-04:** Consulta de Zonas Disponibles
* **HU-05:** Reserva de Cupo
* **HU-06:** Pago Simulado
* **HU-07:** Cancelación de Reserva
* **HU-08:** Visualización de Historial de Reservas
* **HU-09:** Gestión de Zonas (Administrador)
* **HU-10:** Visualización de Dashboard Administrativo
* **HU-11:** Gestión de Usuarios (Administrador)

---

## 10. Supuestos y Limitaciones

* El sistema opera exclusivamente en un entorno académico.
* No se integra con pasarelas bancarias reales.
* No incluye geolocalización en tiempo real.
* No contempla una aplicación móvil nativa.