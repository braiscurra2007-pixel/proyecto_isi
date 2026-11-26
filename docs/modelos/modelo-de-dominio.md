# Modelo de dominio de Proyecto Simbiosis

| Versión | Fecha | Estado |
| --- | --- | --- |
| 1.1 | 24/11/2026 | Plantilla |

Al crear el modelo a partir de esta plantilla, actualiza esta tabla con la versión, la fecha y el estado del documento de trabajo.

## 1 Propósito y alcance

Hecho 3.1. El resto está pendiente.

## 2 Fuentes y convenciones

Consulta el [acta de información del dominio](../captura/acta-acuerdos-informacion-dominio.md), el [Documento de Visión](../vision/vision_y_alcance.md), la [SRS y su glosario](../requisitos/srs.md) y el [catálogo](../requisitos/catalogo-requisitos.md). Distingue los acuerdos confirmados de las propuestas provisionales y de los aspectos aplazados.

Representa clases conceptuales, atributos y relaciones. Cada clase pertenece a un paquete de origen y puede aparecer en varias vistas del mismo modelo. Los nombres de archivo no llevan versiones; Git conserva los estados registrados.

## 3 Vistas del modelo de dominio

Exporta cada vista trabajada a PNG en `docs/modelos/imagenes/` y añade aquí su imagen mediante un enlace relativo. Mientras una imagen no exista, conserva únicamente el texto de pendiente; no añadas enlaces rotos.

### 3.1 Gestión de usuarios

![Gestión de usuarios](imagenes/clases-dominio-gestion-usuarios.png)

### 3.2 Gestión de recetas

Pendiente. Imagen prevista: `clases-dominio-gestion-recetas.png`. Fuente principal: acta §3 y acuerdos del apartado 9.

### 3.3 Foro

Pendiente. Imagen prevista: `clases-dominio-foro.png`. Fuente principal: acta §4 y acuerdos del apartado 9.

### 3.4 Gestión de datos de salud

Pendiente. Imagen prevista: `clases-dominio-gestion-datos-salud.png`. Fuente principal: acta §5 y acuerdos del apartado 9.

### 3.5 Gestión de publicaciones de salud

Pendiente. Imagen prevista: `clases-dominio-gestion-publicaciones-salud.png`. Fuente principal: acta §6 y acuerdos del apartado 9.

### 3.6 Moderación de contenidos

Pendiente. Imagen prevista: `clases-dominio-moderacion-contenidos.png`. Fuente principal: acta §7 y acuerdos del apartado 9.

### 3.7 Guía interactiva

Pendiente. Imagen prevista: `clases-dominio-guia-interactiva.png`. Fuente principal: acta §8 y acuerdos del apartado 9.

### 3.8 Organización en paquetes

Pendiente. Imagen prevista: `paquetes-dominio.png`. Paquete raíz: `Dominio`. Paquetes funcionales: `01 Usuarios`, `02 Recetas`, `03 Foro`, `04 Datos de Salud`, `05 Publicaciones de Salud`, `06 Moderación de Contenidos`, `07 Guía Interactiva`.

Incluye las clases que ayuden a explicar la organización. Por cada dependencia, indica qué clase referenciada la justifica y cuál es su paquete de origen. Conserva el carácter parcial del trabajo si todavía faltan áreas.

## 4 Justificación de las decisiones

- **`Usuario` abstracta con cuatro perfiles.** `Usuario` es una clase abstracta y `Paciente`, `Cuidador`, `Nutricionista` y `Coordinador` son sus subclases, con restricción `{overlapping, complete}`. Cada usuario tiene al menos un perfil y una misma persona puede reunir varios (acta §2.2 y §9.1, «Compatibilidad de perfiles» y «Alcance de los perfiles»).
- **`Cuenta` como clase propia.** El acta atribuye a la cuenta atributos propios (contraseña local, fecha y hora de registro, estado, duración del bloqueo) y las actuaciones del coordinador se realizan sobre una cuenta (§2.1 y §2.5). Se mantiene la relación 1..1 con `Usuario` porque cada persona tiene una única cuenta personal (§9.1, FR-218). Es una decisión de modelado, no un acuerdo expreso del acta.
- **Relación de cuidado como asociación.** *Cuida* se representa como asociación entre `Cuidador` (0..*) y `Paciente` (0..1), sin clase propia. El acta solo considera las relaciones aceptadas y vigentes, y aplaza las solicitudes pendientes y las finalizadas (§2.3 y §9.1, FR-219).
- **Dirección compartida y opcional.** Un usuario tiene 0..1 direcciones y cada dirección está asociada a 1..* usuarios (§2.1).
- **Preferencias dietéticas solo para pacientes.** La asociación se establece únicamente con `Paciente` (§2.1 y §9.1, FR-220). Vegana, sin gluten y baja en carbohidratos son valores del atributo `nombre`, no clases.
- **Aprobación por el coordinador.** Cada cuidador y cada nutricionista habilitado tiene un único coordinador que aprobó su perfil, y un coordinador puede aprobar ninguno o varios (§2.2).
- **Auditoría.** `Actuacion` se compone en `HistorialAuditoria` (composición): cada actuación pertenece a un único historial y se elimina con él (§2.5 y §9.1). Cada actuación la realiza un único coordinador. El extremo de `Cuenta` en la asociación con `Actuacion` es 0..1 porque, al eliminar una cuenta, sus actuaciones permanecen sin asociación a ella y sin copia del alias (§2.5 y §9.1).
- **Documentación profesional.** Se modela 1..1 entre `Nutricionista` y `DocumentacionProfesional` según la lectura de «cada nutricionista aporta una documentación» y «cada documentación corresponde a un único nutricionista» (§2.4). Ver la cuestión abierta en §6.

## 5 Fuentes de las vistas

| Vista | Apartado del acta | Otras referencias |
| --- | --- | --- |
| Gestión de usuarios | §2.1–2.5 y §9.1; trazabilidad en §10.1 | [Documento de Visión](../vision/vision_y_alcance.md) §2.2; [SRS](../requisitos/srs.md) §9 (glosario); [catálogo](../requisitos/catalogo-requisitos.md): FR-185, FR-190, FR-191, FR-193, FR-194, FR-211, FR-212, FR-218, FR-219 y FR-220 |

## 6 Cuestiones abiertas

**Aspectos aplazados por el acta (§9.1).** No se modelan en esta versión:

- Solicitudes pendientes de cuidado, relaciones finalizadas y sucesivas relaciones entre las mismas personas.
- Tipos concretos de documentos admisibles, nuevas aportaciones e historial de revisiones de la acreditación profesional.
- Expedientes adicionales de aprobación e historiales separados de revisión documental.
- Condiciones de activación, suspensión, inactividad, expulsión y eliminación de la cuenta, incluidos sus plazos. Solo se conservan el estado y, cuando procede, la duración del bloqueo.
- Plazos y condiciones de conservación, y la identificación de la autoría del contenido publicado tras eliminar una cuenta. La eliminación de cuentas de coordinador no se contempla.

**Dudas propias del modelado:**

- ¿Cada nutricionista puede aportar una sola documentación (1..1) o varias (1..*)? El acta dice «una documentación», pero las nuevas aportaciones están aplazadas.
- ¿Debe `Cuenta` ser una clase independiente o fusionarse con `Usuario`? El acta no lo fija.
- ¿Qué valores puede tomar el atributo `estado` de `Cuenta`? El acta no los enumera, y las condiciones de uso de la cuenta están aplazadas.

## 7 Revisión y evolución

Resume el estado del modelo y las decisiones revisadas. Guarda el documento y sus imágenes en el mismo commit para poder recuperar una versión completa.
