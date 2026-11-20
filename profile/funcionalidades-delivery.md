# Sistema de Delivery: Especificación funcional (v6)

Documento vivo. Se amplía módulo por módulo.

**Leyenda:** ⭐ MVP · 💡 sugerido por el análisis · ❓ por confirmar (ver sección 19)

**Cambios de la v6:** Parte 2 con el **detalle por pantalla** de cada módulo (secciones 12 a 18). **Cambios de la v5:** funciones definitivas de los dos admins (secciones 11.4 y 11.5). **Cambios de la v4:** catálogo cargado por cada negocio, control de precio en el flujo C (con solución para negocios sin comprobante), tarifario por empresa de delivery, tarifa de viaje en vano configurable, proceso de devolución cuando la causa es del negocio o del repartidor, y asignación confirmada.

---

## 1. Roles del sistema

| Rol                          | Plataforma      | Qué hace                                                                                  |
| ---------------------------- | --------------- | ----------------------------------------------------------------------------------------- |
| Cliente                      | Web + app móvil | Descubre negocios, pide, paga, sigue su pedido y califica                                 |
| Negocio                      | Web + app móvil | Gestiona catálogo, recibe y prepara pedidos, publica promociones                          |
| Repartidor                   | App móvil       | Acepta pedidos, recoge, entrega y cobra su envío                                          |
| Admin de empresa de delivery | Web             | Registra su empresa, capta y controla a sus repartidores, define tarifas                  |
| Admin del sistema (creador)  | Web             | Crea y gestiona empresas de delivery, negocios, zonas, comisiones y configuración general |

Los repartidores pertenecen a una **empresa de delivery**. El cliente **ve a qué empresa pertenece** su repartidor. El sistema es **multiempresa**.

---

## 2. Tipos de pedido

| Flujo | Nombre                        | Cómo funciona                                                                                                                              |
| ----- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **A** | Delivery con negocio afiliado | El negocio confirma primero, luego se busca repartidor, luego el cliente paga, luego se prepara                                            |
| **B** | Recojo en local               | El negocio acepta, el cliente paga, el negocio prepara y el cliente recoge. **No hay repartidor**                                          |
| **C** | Delivery por encargo          | El negocio tiene cuenta y catálogo, pero **no interactúa con los pedidos**. El repartidor consulta qué hay disponible y todo depende de él |

---

## 3. Modelo de pago

El sistema **no maneja el dinero**: cada parte cobra directamente lo suyo, y la plataforma solo registra y controla.

| Flujo             | Qué paga el cliente | A quién                                                         |
| ----------------- | ------------------- | --------------------------------------------------------------- |
| **A** Delivery    | Productos + envío   | Productos → **negocio** (su QR). Envío → **repartidor** (su QR) |
| **B** Recojo      | Productos           | **Negocio** (su QR)                                             |
| **C** Por encargo | Productos + envío   | **Repartidor** (su QR), antes de que compre                     |

- ⭐ Cada receptor **confirma su propio pago** desde su app
- ⭐ El pedido pasa a **cola** solo cuando todos los pagos del pedido están confirmados
- 💡 El cliente puede subir una **captura del comprobante** para acelerar la confirmación
- 💡 La confirmación es manual al inicio (el receptor ve el pago en su banco). La verificación automática requiere integración bancaria y queda para una versión futura
- ⭐ **No hay reembolsos cuando la causa es del cliente.** Si la causa es del negocio o del repartidor, **devuelve el responsable** (ver sección 5.6)

---

## 4. Guía de estados del pedido

### 4.1 Flujo A: Delivery con negocio afiliado

```
PENDIENTE_NEGOCIO → BUSCANDO_REPARTIDOR → ESPERANDO_PAGO → PAGO_POR_CONFIRMAR
→ EN_COLA → EN_PREPARACION → LISTO_PARA_RECOGER → EN_CAMINO
→ LLEGO_AL_CLIENTE → VERIFICANDO_ENTREGA → ENTREGADO → FINALIZADO
```

| #   | Estado                | Lo dispara                                    | Lo que ve el cliente                                                                                                                                                                                                               | Siguiente / salidas                    |
| --- | --------------------- | --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| 1   | `PENDIENTE_NEGOCIO`   | Cliente envía el pedido                       | "Esperando confirmación del negocio"                                                                                                                                                                                               | → 2 · `RECHAZADO_NEGOCIO` · `EXPIRADO` |
| 2   | `BUSCANDO_REPARTIDOR` | Negocio acepta (indica tiempo de preparación) | "Buscando repartidor"                                                                                                                                                                                                              | → 3 · `SIN_REPARTIDOR`                 |
| 3   | `ESPERANDO_PAGO`      | Un repartidor acepta y queda asignado         | Datos del repartidor (foto, nombre, móvil, correo, vehículo, **empresa**) + **monto exacto del envío** (tarifa de su empresa) + **dos QR**: negocio (productos) y repartidor (envío). Si no acepta el monto, cancela **sin costo** | → 4 · `CANCELADO_POR_NO_PAGO`          |
| 4   | `PAGO_POR_CONFIRMAR`  | Cliente indica "ya pagué"                     | "Esperando confirmación del pago"                                                                                                                                                                                                  | → 5 · `PAGO_RECHAZADO` (vuelve a 3)    |
| 5   | `EN_COLA`             | Negocio y repartidor confirman sus pagos      | "Pago confirmado, tu pedido está en cola"                                                                                                                                                                                          | → 6                                    |
| 6   | `EN_PREPARACION`      | Negocio                                       | "En preparación"                                                                                                                                                                                                                   | → 7                                    |
| 7   | `LISTO_PARA_RECOGER`  | Negocio                                       | "Listo, el repartidor lo recogerá"                                                                                                                                                                                                 | → 8                                    |
| 8   | `EN_CAMINO`           | Repartidor recoge                             | **Mapa en tiempo real**                                                                                                                                                                                                            | → 9                                    |
| 9   | `LLEGO_AL_CLIENTE`    | Repartidor                                    | Notificación "Tu pedido llegó"                                                                                                                                                                                                     | → 10 · `CLIENTE_AUSENTE`               |
| 10  | `VERIFICANDO_ENTREGA` | Intercambio de códigos                        | Pide ingresar el código del repartidor                                                                                                                                                                                             | → 11 · `CODIGO_NO_COINCIDE`            |
| 11  | `ENTREGADO`           | Ambos códigos validados                       | "Pedido entregado, califica"                                                                                                                                                                                                       | → 12                                   |
| 12  | `FINALIZADO`          | Calificaciones hechas (o plazo vencido)       | Historial                                                                                                                                                                                                                          | fin                                    |

### 4.2 Flujo B: Recojo en local (sin repartidor)

```
PENDIENTE_NEGOCIO → ACEPTADO → ESPERANDO_PAGO → PAGO_POR_CONFIRMAR
→ EN_COLA → EN_PREPARACION → LISTO_PARA_RECOGER → VERIFICANDO_ENTREGA → ENTREGADO → FINALIZADO
```

| #   | Estado                       | Lo dispara              | Notas                                                                                    |
| --- | ---------------------------- | ----------------------- | ---------------------------------------------------------------------------------------- |
| 1   | `PENDIENTE_NEGOCIO`          | Cliente                 | Espera respuesta del negocio                                                             |
| 2   | `ACEPTADO`                   | Negocio                 | Indica "estará en X minutos"                                                             |
| 3   | `ESPERANDO_PAGO`             | Automático al aceptar   | Cliente paga por el **QR del negocio**                                                   |
| 4   | `PAGO_POR_CONFIRMAR`         | Cliente                 | El negocio confirma el pago                                                              |
| 5   | `EN_COLA` → `EN_PREPARACION` | Negocio                 |                                                                                          |
| 6   | `LISTO_PARA_RECOGER`         | Negocio                 | "Ya puedes pasar a recoger"                                                              |
| 7   | `VERIFICANDO_ENTREGA`        | Cliente en el local     | **Mismo intercambio de códigos** que con el repartidor, pero entre **cliente y negocio** |
| 8   | `ENTREGADO` → `FINALIZADO`   | Ambos códigos validados | Solo califica al negocio                                                                 |

**Excepciones:** `RECHAZADO_NEGOCIO` · `EXPIRADO` · `CANCELADO_POR_NO_PAGO` · `CANCELADO_CLIENTE` · `NO_RECOGIDO` · `CODIGO_NO_COINCIDE`

### 4.3 Flujo C: Delivery por encargo (negocio no interactúa)

```
PENDIENTE_REPARTIDOR → CONSULTANDO_NEGOCIO → POR_CONFIRMAR_CLIENTE → ESPERANDO_PAGO
→ PAGO_POR_CONFIRMAR → COMPRANDO → EN_CAMINO → LLEGO_AL_CLIENTE
→ VERIFICANDO_ENTREGA → ENTREGADO → FINALIZADO
```

| #   | Estado                                                                                | Lo dispara         | Notas                                                                                                                                                              |
| --- | ------------------------------------------------------------------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | `PENDIENTE_REPARTIDOR`                                                                | Cliente            | Se publica a repartidores, no al negocio                                                                                                                           |
| 2   | `CONSULTANDO_NEGOCIO`                                                                 | Repartidor acepta  | Consulta con el negocio qué hay disponible                                                                                                                         |
| 3   | `POR_CONFIRMAR_CLIENTE`                                                               | Repartidor reporta | Qué hay, qué no y el precio final, con **evidencia** (sección 4.4). Si el cliente **rechaza** → `CANCELADO_SIN_COSTO` o `CANCELADO_CON_TARIFA_VIAJE` (sección 5.7) |
| 4   | `ESPERANDO_PAGO`                                                                      | Cliente acepta     | Paga productos + envío al **QR del repartidor**                                                                                                                    |
| 5   | `PAGO_POR_CONFIRMAR`                                                                  | Cliente            | El repartidor confirma                                                                                                                                             |
| 6   | `COMPRANDO`                                                                           | Repartidor         | Recoge/compra el pedido                                                                                                                                            |
| 7   | `EN_CAMINO` → `LLEGO_AL_CLIENTE` → `VERIFICANDO_ENTREGA` → `ENTREGADO` → `FINALIZADO` |                    | Igual que el flujo A                                                                                                                                               |

**Excepciones:** `SIN_REPARTIDOR` · `NADA_DISPONIBLE` · `CANCELADO_SIN_COSTO` · `CANCELADO_CON_TARIFA_VIAJE` · `CANCELADO_REPARTIDOR` · `CLIENTE_AUSENTE` · `CODIGO_NO_COINCIDE`
Califica al **repartidor** y, de forma opcional, al **negocio**.

### 4.4 Control de precio en el flujo C

El repartidor reporta el precio final, así que necesita un control. El **cliente siempre aprueba** el precio antes de pagar (`POR_CONFIRMAR_CLIENTE`). Además, cada negocio marca en su perfil si **emite comprobante o ticket**.

| Tipo de negocio                               | Evidencia que exige el sistema                                                                                                                                                                                                                                                                            |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Emite ticket o comprobante                    | El repartidor sube la **foto del ticket**. Queda visible para el cliente y para el admin                                                                                                                                                                                                                  |
| No emite comprobante (negocios informales) 💡 | 1) Se usa el **precio del catálogo** del negocio como referencia. 2) Si el precio reportado es distinto, el repartidor indica el motivo y sube una **foto del producto con el precio visible** o del lugar. 3) Las diferencias mayores a una **tolerancia configurable** (💡 10%) se marcan para revisión |

**Controles adicionales** 💡

- El cliente puede **reportar un sobreprecio** y se abre una incidencia
- El sistema detecta repartidores con diferencias de precio frecuentes
- Productos fuera del catálogo: el repartidor indica el precio y adjunta foto, y el cliente decide si acepta

---

## 5. Casos de excepción definidos

### 5.1 Cancelaciones (regla general)

- **Antes de pagar:** libre y sin costo
- **Después de pagar:** se permite cancelar, se **avisa a todas las partes**, y **no hay devolución**

| Caso                                  | Estado en que ocurre   | Qué pasa                                                  | Pago                                                          |
| ------------------------------------- | ---------------------- | --------------------------------------------------------- | ------------------------------------------------------------- |
| Cliente cancela antes de pagar        | 1 a 3                  | Pedido cancelado, se avisa a las partes                   | Sin costo                                                     |
| Cliente cancela después de pagar      | EN_COLA a EN_CAMINO    | `CANCELADO_CLIENTE`, se avisa a negocio y repartidor      | **Sin devolución**                                            |
| Cliente no paga a tiempo              | ESPERANDO_PAGO         | `CANCELADO_POR_NO_PAGO` automático                        | No aplica                                                     |
| Negocio rechaza o no responde         | PENDIENTE_NEGOCIO      | `RECHAZADO_NEGOCIO` / `EXPIRADO`                          | Sin costo                                                     |
| Negocio cancela después del pago      | EN_COLA a LISTO        | `CANCELADO_NEGOCIO` + incidencia de devolución automática | **Devuelve el negocio** (ver 5.6)                             |
| Repartidor cancela antes de recoger   | ESPERANDO_PAGO a LISTO | Vuelve a `BUSCANDO_REPARTIDOR`, se avisa al cliente       | Si ya cobró el envío, **lo devuelve el repartidor** (ver 5.6) |
| Repartidor cancela después de recoger | EN_CAMINO              | Incidencia grave + devolución automática                  | **Devuelve el repartidor** productos + envío (ver 5.6)        |
| Cliente ausente                       | LLEGO_AL_CLIENTE       | Ver 5.2                                                   | **Sin devolución**                                            |
| Cliente no recoge (flujo B)           | LISTO_PARA_RECOGER     | `NO_RECOGIDO` tras el tiempo límite                       | **Sin devolución**                                            |

### 5.2 Cliente ausente

1. El repartidor llama al cliente **cada 3 minutos**
2. Espera máximo **6 minutos**
3. Después decide: **esperar más** o **cancelar y quedarse con el pedido**
4. Estado `CLIENTE_AUSENTE`, **sin reembolso**
5. 💡 El repartidor puede dejar **calificación negativa** al cliente
6. 💡 Las llamadas quedan registradas como evidencia

### 5.3 Código no coincide

- Estado `CODIGO_NO_COINCIDE`
- Se registra un **llamado de atención** a quien corresponda
- Se revisa con el **control de ubicación del repartidor en el mapa** (el sistema ya muestra su ubicación)
- 💡 Máximo 3 intentos antes de pasar a `CON_INCIDENCIA`

### 5.4 Incidencias (`CON_INCIDENCIA`)

| Quién reclama | Motivos típicos                                                      |
| ------------- | -------------------------------------------------------------------- |
| Cliente       | Pedido incompleto o equivocado, demora excesiva, repartidor no llegó |
| Negocio       | Repartidor no recogió, cliente ausente                               |
| Repartidor    | Cliente no responde, dirección falsa, negocio no entrega             |

- Se registra con fecha, estados e historial de ubicación
- Lo revisa el admin de la empresa de delivery (repartidor) o el admin del sistema (negocios y empresas)
- Resultado posible: archivo, llamado de atención, suspensión o bloqueo. **No hay reembolso desde la plataforma**

### 5.5 Escalera de sanciones 💡

`Aviso` → `Llamado de atención formal` → `Suspensión temporal` → `Bloqueo`
Aplica a clientes, negocios y repartidores. Cada nivel queda en su historial.

### 5.6 Proceso de devolución (causa del negocio o del repartidor)

**Principio:** "no hay devolución" aplica cuando la causa es del **cliente**. Si la causa es del **negocio** o del **repartidor**, devuelve el responsable. Como la plataforma no maneja el dinero, la devolución es **directa** entre las partes y el sistema la **controla**.

**Pasos**

1. Se detecta la causa (cancelación del negocio o del repartidor, o no entrega por su culpa) y el pedido pasa al estado de cancelación del responsable
2. Se abre automáticamente una **incidencia de devolución** con monto, responsable y plazo. Se avisa al cliente, al responsable y al admin que corresponda
3. El cliente indica dónde recibir el dinero (💡 puede guardar su QR o cuenta de devolución en el perfil)
4. El responsable devuelve por QR o transferencia y sube el **comprobante** al sistema
5. El cliente confirma "recibí mi devolución" (💡 si no responde en 72 h, se da por confirmada)
6. La incidencia se cierra como `DEVOLUCION_CONFIRMADA`
7. Si el responsable **no devuelve en el plazo** (💡 24 h) pasa a `DEVOLUCION_VENCIDA`: se escala al admin (empresa de delivery si es repartidor, admin del sistema si es negocio), se aplica sanción y la **cuenta se bloquea hasta que devuelva**. Negocio: sus productos dejan de mostrarse. Repartidor: no recibe pedidos. La deuda queda registrada junto a las comisiones
8. Si el cliente no está de acuerdo, puede **disputar** y el admin decide

**Quién devuelve qué** (recomendado)

| Caso                                                        | Devuelve                         | Qué devuelve                                                                                                                                                |
| ----------------------------------------------------------- | -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Negocio cancela después del pago (flujo A)                  | Negocio                          | Los **productos**. El **envío** lo devuelve el repartidor si aún no salió al negocio. Si ya salió, conserva su pago y el negocio devuelve también ese monto |
| Negocio cancela después del pago (flujo B)                  | Negocio                          | Los **productos**                                                                                                                                           |
| Repartidor cancela antes de recoger (flujos A y C)          | Repartidor                       | El **envío** (en el flujo C, **todo** lo pagado). En el flujo A entra otro repartidor y el cliente paga su envío; los productos ya pagados siguen válidos   |
| Repartidor cancela después de recoger (flujo A)             | Repartidor                       | **Productos + envío**. El negocio ya entregó y conserva su cobro                                                                                            |
| Fuerza mayor del repartidor (accidente, falla del vehículo) | Según revisión                   | Se reasigna a otro repartidor si es posible. Si no, el admin de la empresa evalúa                                                                           |
| Pedido incompleto o equivocado (reclamo)                    | Negocio (A y B) o repartidor (C) | Devolución parcial si el admin lo confirma con evidencia                                                                                                    |
| Cliente cancela, está ausente o no paga                     | Nadie                            | **Sin devolución**                                                                                                                                          |

### 5.7 Viaje en vano (flujo C)

Ocurre cuando el repartidor consulta al negocio y el pedido no se concreta.

| Caso                                         | Estado final                                         | Tarifa de viaje  |
| -------------------------------------------- | ---------------------------------------------------- | ---------------- |
| El negocio no tiene nada (`NADA_DISPONIBLE`) | `CANCELADO_SIN_COSTO`                                | **No se cobra**  |
| El cliente rechaza los cambios               | `CANCELADO_SIN_COSTO` o `CANCELADO_CON_TARIFA_VIAJE` | **Configurable** |

- Es **configurable** y puede dejarse **sin cobro**. Lo define la empresa de delivery, dentro de los límites del sistema
- 💡 Valor por defecto: **sin cobro**, porque el cliente aún no pagó nada y cancelar gratis genera confianza al inicio. Reevaluar con datos reales
- Si se activa: es un monto **mínimo y fijo**, se paga al **QR del repartidor**, y 💡 el cliente no puede hacer nuevos pedidos hasta pagarlo
- Nunca se cobra cuando el negocio no tenía el producto

---

## 6. Tiempos límite (configurables)

**Quién configura:** el **admin del sistema** define los valores generales. La **empresa de delivery** ajusta los de repartidores y el **negocio** los suyos, siempre dentro de un mínimo y un máximo que fija el sistema.

| Tiempo                                   | Valor recomendado                                            | Lo ajusta           |
| ---------------------------------------- | ------------------------------------------------------------ | ------------------- |
| Negocio acepta o rechaza el pedido       | **5 min**                                                    | Negocio             |
| Buscar repartidor                        | **10 min** (💡 ampliar el radio de búsqueda a los 3 y 6 min) | Empresa de delivery |
| Cliente paga después de tener repartidor | **10 min**                                                   | Sistema             |
| Receptor confirma un pago                | **5 min** (si no, alerta al admin)                           | Sistema             |
| Repartidor consulta al negocio (flujo C) | **10 min**                                                   | Empresa de delivery |
| Cliente confirma los cambios (flujo C)   | **5 min**                                                    | Sistema             |
| Llamadas a cliente ausente               | cada **3 min**, máximo **6 min**                             | Fijo (acordado)     |
| Cliente recoge pedido (flujo B)          | **30 min** después de listo                                  | Negocio             |
| Responsable devuelve el dinero           | **24 h**                                                     | Sistema             |
| Cliente confirma la devolución           | **72 h** (si no responde, se da por confirmada)              | Sistema             |

---

## 7. Código de entrega

### Lo que definiste

Cada parte (cliente y repartidor) tiene **su propio código**. Se los intercambian y **cada uno ingresa el del otro** en el sistema. Así se confirma que ambos estaban presentes. Si no coinciden: llamado de atención y control con la ubicación en el mapa. En recojo en local, lo mismo entre **cliente y negocio**.

### Opciones consideradas

| Opción                            | Cómo funciona                                                                                              | Ventajas                                          | Riesgos                                                              |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------- | -------------------------------------------------------------------- |
| **1. Códigos cruzados** (tu idea) | Cada uno tiene su código y se ingresan mutuamente                                                          | Confirma a las dos partes, difícil de falsificar  | Un paso más para el cliente                                          |
| **2. Código único**               | El cliente muestra un código y el repartidor lo ingresa                                                    | Muy simple                                        | El repartidor podría pedir el código por teléfono sin estar presente |
| **3. Cruzados + ubicación** 💡    | Opción 1 y además el sistema solo deja ingresar el código si el repartidor está cerca del punto de entrega | Máxima seguridad, usa lo que ya tienes en el mapa | Depende de que el GPS funcione bien                                  |
| **4. Escaneo de QR**              | El cliente escanea el QR del repartidor (o al revés)                                                       | Rápido, sin escribir                              | Requiere cámara y buena luz                                          |

**Recomendación:** opción **1 + validación de ubicación** (opción 3). Es tu idea más el control de mapa que ya mencionaste.

---

## 8. Tarifa de envío

- ⭐ **Cada empresa de delivery maneja su propio tarifario**, calculado por **distancia**
- Ejemplo: **3 por los primeros 3 km** y **+1 por cada kilómetro adicional**
- La distancia se mide del negocio al punto de entrega

### Cómo se muestra al cliente

Como el cliente no sabe qué empresa le tocará, el monto se muestra en dos momentos:

| Momento                                        | Qué ve el cliente                                                                                                                                                                     |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Antes de pedir (producto y carrito)            | ⭐ **"Envío desde X"** (confirmado): la tarifa más baja entre las empresas con repartidores conectados cerca. Si el negocio eligió una empresa, ve el monto **exacto** de esa empresa |
| Cuando un repartidor acepta (`ESPERANDO_PAGO`) | El **monto exacto** de la empresa de ese repartidor, con el botón "Aceptar y pagar". Si no lo acepta, cancela **sin costo**                                                           |

💡 El sistema puede fijar un **mínimo y un máximo** por zona para evitar tarifas abusivas.

---

## 9. Comisiones

- ⭐ Se cobra comisión al **negocio** y a la **empresa de delivery**
- ⭐ Es para **control de pago y cobro del administrador del sistema**
- 💡 Como la plataforma no maneja el dinero, el sistema solo **registra** la comisión de cada pedido entregado y calcula el saldo por período
- 💡 El admin define tipo (porcentaje o monto fijo) y valor, por negocio y por empresa
- 💡 Vista de cobros: saldo pendiente, pagado, historial y suspensión por mora

---

## 10. Pago en efectivo: análisis

El flujo actual exige **pagar antes de preparar**. Eso evita pedidos falsos. El efectivo rompe esa protección.

| Opción                                 | Cómo funciona                                                                               | Riesgo                                                                               |
| -------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| **1. Solo digital** (QR/transferencia) | Sin efectivo                                                                                | Casi ninguno. Excluye a clientes sin banca móvil                                     |
| **2. Híbrida** 💡                      | **Productos por QR** al negocio, y el **envío en efectivo** al repartidor al entregar       | Bajo: el negocio cobra seguro y el repartidor arriesga solo el envío                 |
| **3. Efectivo total con reputación**   | El cliente paga todo al repartidor, solo para clientes con historial limpio y tope de monto | Alto: pedidos falsos, el repartidor adelanta dinero al negocio, rendición de cuentas |

**Recomendación:** MVP con la **opción 1**. En una segunda fase, la **opción 2**, y solo después, la opción 3 con reglas de reputación. En recojo (flujo B) el negocio podría activar efectivo en el local bajo su propio riesgo.

---

## 11. Módulos

### 11.1 Cliente (web + app móvil)

**Cuenta**

- ⭐ Registro/inicio de sesión. **Obligatorios:** primer nombre, primer apellido, celular, correo. **Opcionales:** otro nombre, otro apellido, foto
- ⭐ Verificación del celular con OTP por SMS o WhatsApp (tiene costo por mensaje)
- 💡 Verificación del correo

**Direcciones**

- ⭐ Varias direcciones guardadas con etiqueta (Casa, Trabajo, otras)
- ⭐ Al pedir: ubicación actual, una guardada o un punto en el mapa
- ⭐ Una vez confirmado el pedido, la ubicación **no se edita**

**Panel "Para ti" (publicidad tipo red social)**

> Nombre del panel: **Para ti**.

- ⭐ Los negocios publican imagen + texto
- ⭐ El cliente puede **seguir**, **comentar**, dar **me gusta** y **compartir**
- ⭐ **Compartir** genera un enlace: con la app se abre dentro de ella; sin la app se ve una página web solo con **imagen, comentario y nombre de la empresa**
- ⭐ **Seguir** funciona como favoritos
- ⭐ El feed muestra publicaciones de lo que sigue **y también de otros según sus gustos** (tipo TikTok)
- 💡 Los gustos se calculan con pedidos, búsquedas, me gusta y seguidos
- 💡 Reportar publicaciones y comentarios

**Panel de negocios**

- ⭐ Búsqueda por **nombre**
- ⭐ Filtros: tipo, abiertos/cerrados, cercanía, calificación, favoritos
- ⭐ Acceso al panel **Navegar**

**Navegar (mapa)**

- ⭐ Mapa en tiempo real con la ubicación del cliente y los negocios con su nombre
- ⭐ Si tiene la app **Tupiza En Línea**, se redirige a su navegación en tiempo real. La integración se resuelve en el desarrollo, ya que es una app de la misma empresa

**Búsqueda por características**
| Modo | Qué muestra |
|---|---|
| Por negocio | Lista de negocios, con filtro por tipo de comida o producto |
| Por características | **Productos** que coinciden, con nombre del negocio y precio |

Ejemplo: escribir "pollo" muestra "pollo 14 piezas" y similares, con negocio y precio. También sirve para marcas o características ("coca cola", "2 litros"). Desde el resultado se puede **entrar al negocio** o **ir directo al producto**.

**Hacer un pedido**

- ⭐ En el producto: nombre del negocio, precio, **tiempo estimado de delivery** y **costo de delivery** (sección 8)
- ⭐ Carrito, tipo de pedido (delivery / recojo) y dirección
- ⏸ Pedidos con más de un negocio: **pospuesto**

**Seguimiento, entrega y calificación**

- ⭐ Estado según la guía de la sección 4
- ⭐ Ve **quién es su repartidor**: nombre, foto, número, correo, vehículo y **empresa de delivery**
- ⭐ Mapa en tiempo real cuando va en camino
- ⭐ Notificación push cuando el repartidor **llega**
- ⭐ Intercambio de códigos (sección 7)
- ⭐ Califica al **negocio** y al **repartidor**

### 11.2 Negocio (web + app móvil)

**Perfil**

- ⭐ El **admin del sistema crea la cuenta** y el negocio completa su perfil
- ⭐ Ubicación (X,Y), categoría, información, horarios
- ⭐ **Cada negocio carga su propio catálogo** con productos y precios
- ⭐ **QR de cobro** propio
- ⭐ Marca si **emite comprobante o ticket** (para el control de precio del flujo C)

**Control de cantidad (opcional por producto)**
| Configuración | Comportamiento |
|---|---|
| **Con control por día** | El cliente ve cuántas unidades hay. Al llegar a **0** el producto desaparece |
| **Sin control** | Aparece siempre (el negocio puede ocultarlo manualmente) |

**Pedidos**

- ⭐ **Delivery (flujo A):** el negocio confirma primero, el sistema busca repartidor, el cliente paga, pasa a cola y luego a preparación
- ⭐ **El negocio define su modalidad de atención**: con confirmación (flujos A y B) y/o por encargo (flujo C), y puede cambiarla. 💡 Puede combinarlas por horario (por ejemplo, con confirmación en su horario de atención y por encargo fuera de él)
- ⭐ **Recojo (flujo B):** acepta, indica tiempo, confirma pago, prepara y verifica con código
- ⭐ Ve al repartidor asignado y su estado (en camino al negocio, etc.)
- ⭐ Confirma el pago que le corresponde
- ⭐ Puede elegir, **opcionalmente**, con qué empresa de delivery trabajar
- **Flujo C:** tiene cuenta y catálogo, pero **no interviene** en el pedido (no recibe ni confirma)

**Publicidad**

- ⭐ Sube promociones al panel del cliente, **máximo 3 imágenes por día**

**Reportes**

- ⭐ Ventas por día, producto y hora pico
- ⭐ Por **tipo de pedido** (delivery / recojo) y por repartidor
- ⭐ Cuánto ganó por día y por mes
- ⭐ Clientes recurrentes
- 💡 Comisiones generadas y saldo pendiente

### 11.3 Repartidor (app móvil)

**Registro**

- ⭐ Nombres, apellidos, celular, correo (con confirmación)
- ⭐ **Foto obligatoria** y licencia de conducir
- ⭐ **Más de un vehículo**, indicando con cuál trabaja
- ⭐ **Empresa de delivery** a la que pertenece
- ⭐ Aprobación de la administración de su empresa
- ⭐ **QR de cobro** propio

**Conexión**

- ⭐ Conectarse / desconectarse
- ⭐ Ver **todos los repartidores conectados** (de todas las empresas)

**Panel de pedidos**

- ⭐ Lista de **pedidos disponibles** y **realizados hoy**
- ⭐ Filtros por fecha, negocio y tipo de pedido
- ⭐ Detalle: quién pide, de dónde y a dónde, tipo, mapa y **cómo llegar al negocio** y luego al cliente
- ⭐ Aceptar o rechazar. Si acepta, queda asignado
- ⭐ Confirma el pago del envío (flujos A y C)
- ⭐ Flujo C: adjunta la **evidencia de precio** (sección 4.4)
- ⭐ Pedidos disponibles: por defecto se ofrecen a repartidores cercanos de **todas las empresas**

**Al llegar con el cliente:** reglas de la sección 5.2 y códigos de la sección 7.

**Cierre**

- ⭐ Califica al **negocio** y al **cliente**, positiva o negativamente
- ⭐ Reportes de ganancias por pedido y por período

### 11.4 Admin de empresa de delivery (web)

**Alcance:** administra su flota. Solo ve **sus** repartidores y los pedidos de ellos. Sanciona a sus repartidores.
**Fase:** ⭐ MVP · 💡 recomendada (se construye tras el MVP) · 🔮 versión posterior. Todo lo listado está **dentro del alcance**.
**Descartado:** E2 (usuarios internos con roles) y E18 (bonos e incentivos).

| Cód. | Área         | Función                                                                                           | Fase |
| ---- | ------------ | ------------------------------------------------------------------------------------------------- | ---- |
| E1   | Empresa      | Perfil de la empresa (nombre, logo, contacto). El cliente ve nombre y logo                        | ⭐   |
| E3   | Repartidores | Código o enlace de invitación para que los repartidores se afilien a su empresa                   | ⭐   |
| E4   | Repartidores | Verificar y aprobar o rechazar registros (identidad, licencia, vehículos, foto)                   | ⭐   |
| E5   | Repartidores | Lista y ficha con estado (conectado, en servicio, desconectado, suspendido)                       | ⭐   |
| E6   | Repartidores | Suspender, bloquear y reactivar                                                                   | ⭐   |
| E7   | Repartidores | Vencimiento de documentos (licencia, seguro) con alertas                                          | 💡   |
| E8   | Operación    | Monitoreo en vivo: mapa con repartidores y pedidos                                                | ⭐   |
| E9   | Operación    | Pedidos de sus repartidores con filtros e historial de estados                                    | ⭐   |
| E10  | Operación    | Reasignar un pedido a otro repartidor                                                             | ⭐   |
| E11  | Operación    | Alertas: repartidor detenido, pedido demorado, sin repartidor                                     | 💡   |
| E12  | Operación    | Chat o llamada con repartidores en servicio                                                       | 💡   |
| E13  | Tarifas      | Tarifario por distancia (base + km adicional)                                                     | ⭐   |
| E14  | Tarifas      | Recargos por horario, lluvia, feriado o alta demanda                                              | 💡   |
| E15  | Tarifas      | Configurar tarifa de viaje en vano y tiempos de su empresa                                        | ⭐   |
| E16  | Finanzas     | Ganancias por repartidor y de la empresa (día, semana, mes)                                       | ⭐   |
| E17  | Finanzas     | Comisión adeudada a la plataforma: saldo, historial y comprobantes                                | ⭐   |
| E19  | Finanzas     | Control de efectivo y rendición (se activa si se habilita efectivo)                               | 🔮   |
| E20  | Calidad      | Calificaciones de sus repartidores                                                                | ⭐   |
| E21  | Calidad      | Incidencias contra sus repartidores: revisar evidencia (llamadas, ubicación, códigos) y sancionar | ⭐   |
| E22  | Calidad      | Historial de llamados de atención por repartidor                                                  | 💡   |
| E23  | Reportes     | Dashboard: pedidos, entregas, cancelaciones, tiempo promedio                                      | ⭐   |
| E24  | Reportes     | Horas pico, zonas de mayor demanda, rendimiento por repartidor, exportar a Excel/PDF              | 💡   |
| E25  | Comunicación | Comunicados a sus repartidores                                                                    | 💡   |

> Sin usuarios internos (E2), la empresa opera con **una cuenta de administrador**.

### 11.5 Administración del sistema (web)

**Alcance:** administra la plataforma completa: empresas, negocios, clientes, zonas, reglas, comisiones y moderación. Ve todo. Sanciona a negocios, clientes y empresas, y atiende los escalamientos (por ejemplo, devoluciones vencidas).
**Descartado:** S24 (soporte con tickets o chat). Las incidencias y reclamos siguen en S21.

| Cód. | Área          | Función                                                                                                                           | Fase |
| ---- | ------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---- |
| S1   | Estructura    | Crear y gestionar empresas de delivery                                                                                            | ⭐   |
| S2   | Estructura    | Crear la cuenta de cada negocio y gestionar sus datos                                                                             | ⭐   |
| S3   | Estructura    | Verificar negocios (documentos, ubicación) antes de activarlos                                                                    | 💡   |
| S4   | Estructura    | Ver repartidores por empresa y por negocio; bloquear en casos graves                                                              | ⭐   |
| S5   | Estructura    | Gestión de clientes: buscar, ver historial, bloquear                                                                              | ⭐   |
| S6   | Estructura    | Personal de la plataforma con roles (super admin, soporte, finanzas, moderador)                                                   | 💡   |
| S7   | Zonas         | Ciudades y zonas de cobertura en mapa (Tupiza primero, escalable)                                                                 | ⭐   |
| S8   | Zonas         | Activar o desactivar zonas y horario de servicio                                                                                  | 💡   |
| S9   | Configuración | Tiempos límite generales con mínimos y máximos                                                                                    | ⭐   |
| S10  | Configuración | Categorías de negocios y tipos de comida o producto (para filtros)                                                                | ⭐   |
| S11  | Configuración | Mínimo y máximo de tarifa de envío por zona                                                                                       | 💡   |
| S12  | Configuración | Reglas del sistema: tolerancia de precio (flujo C), plazo de devolución, intentos de código                                       | 💡   |
| S13  | Configuración | Plantillas de notificaciones y textos legales                                                                                     | 💡   |
| S14  | Configuración | Versión mínima de la app y modo mantenimiento                                                                                     | 🔮   |
| S15  | Comisiones    | Definir comisión (porcentaje o monto fijo) por negocio y por empresa                                                              | ⭐   |
| S16  | Comisiones    | Cobros: saldos por período, pagado, pendiente, mora; registrar pagos                                                              | ⭐   |
| S17  | Comisiones    | Suspensión automática por mora                                                                                                    | 💡   |
| S18  | Comisiones    | Registro de deudas por devolución vencida                                                                                         | ⭐   |
| S19  | Comisiones    | Facturación a negocios y empresas                                                                                                 | 🔮   |
| S20  | Control       | Monitoreo global de pedidos en vivo (todas las empresas)                                                                          | ⭐   |
| S21  | Control       | Bandeja de incidencias y reclamos: evidencia, resolución, disputas de devolución                                                  | ⭐   |
| S22  | Control       | Escalera de sanciones y bloqueos (aviso, llamado, suspensión, bloqueo)                                                            | ⭐   |
| S23  | Control       | Detección de abuso: clientes con muchas cancelaciones o ausencias, repartidores con precios sospechosos, códigos que no coinciden | 💡   |
| S25  | Contenido     | Moderación del panel "Para ti": publicaciones, comentarios y reportes                                                             | ⭐   |
| S26  | Contenido     | Notificaciones masivas (push, SMS, WhatsApp)                                                                                      | 💡   |
| S27  | Contenido     | Cupones y promociones globales                                                                                                    | 🔮   |
| S28  | Métricas      | Dashboard global: pedidos, comisiones generadas, tiempos de entrega, cancelaciones, usuarios activos                              | ⭐   |
| S29  | Métricas      | Reportes por ciudad, empresa y negocio con exportación                                                                            | 💡   |
| S30  | Seguridad     | Auditoría de acciones de los admins                                                                                               | ⭐   |
| S31  | Seguridad     | Respaldos, registro de errores y estado del sistema                                                                               | 🔮   |

---

# PARTE 2: DETALLE POR PANTALLA

Las secciones 12 a 18 desglosan cada módulo de la sección 11 en **pantallas**.

---

## 12. Detalle por pantalla: convenciones

Cada pantalla indica:

- **Muestra:** qué información aparece
- **Acciones:** qué puede hacer el usuario
- **Reglas:** validaciones, límites y comportamientos

**Códigos:** `C` Cliente · `N` Negocio · `R` Repartidor · `AE` Admin de empresa · `AS` Admin del sistema. En los admins, **Cubre** indica los códigos de función (E y S) de las secciones 11.4 y 11.5.

**Reglas generales de toda la plataforma**

- Todo cambio de estado de un pedido guarda fecha, hora, actor y ubicación 💡
- Montos, tarifas y distancias se guardan con los valores vigentes al crear el pedido: un cambio de tarifa no afecta pedidos en curso
- La dirección de entrega se **copia al pedido**: editar una dirección guardada no cambia pedidos ya hechos
- Las horas se muestran en la zona horaria de la ciudad y la moneda es configurable por ciudad 💡
- Toda pantalla tiene estado vacío, sin conexión y error con mensaje claro y acción de reintentar
- Las acciones críticas (cancelar, rechazar, bloquear, sancionar) piden confirmación

---

## 13. Módulo Cliente: detalle por pantalla (web + app móvil)

### C1 Registro e inicio de sesión

- **Muestra:** formulario con **obligatorios** (primer nombre, primer apellido, celular, correo) y **opcionales** (otro nombre, otro apellido, foto)
- **Acciones:** registrarse, iniciar sesión con celular + código OTP, reenviar código, 💡 continuar con Google o Apple
- **Reglas:**
  - El celular y el correo son únicos por cuenta
  - El código OTP llega por SMS o WhatsApp, vence en 5 min y permite 3 intentos 💡
  - El reenvío se habilita tras 60 s 💡
  - 💡 El correo se verifica con un enlace
  - Una cuenta bloqueada ve un mensaje explicando el bloqueo y no puede entrar

### C2 Perfil y cuenta

- **Muestra:** datos personales, foto, direcciones, negocios seguidos
- **Acciones:** editar datos y foto, cambiar celular (pide OTP nuevo), cerrar sesión, 💡 eliminar cuenta
- **Reglas:** los obligatorios no se pueden dejar vacíos; el historial de pedidos se conserva aunque se elimine la cuenta 💡

### C3 Mis direcciones

- **Muestra:** lista con etiqueta (**Casa**, **Trabajo** u otra), dirección y referencia
- **Acciones:** agregar (mapa con pin, búsqueda o ubicación actual), editar, eliminar, 💡 marcar como predeterminada
- **Reglas:**
  - Cada dirección tiene etiqueta y coordenadas
  - Si el punto está **fuera de la zona de cobertura**, se avisa y no se puede usar para pedir
  - 💡 Campo de referencia (casa azul, frente a la plaza)
  - Editar una dirección **no cambia** pedidos ya hechos

### C4 Inicio

- **Muestra:** buscador, accesos a **Negocios**, **Navegar** y **Para ti**, banner del pedido activo con su estado, 💡 negocios cercanos abiertos
- **Acciones:** buscar, abrir cada panel, tocar el banner para ir al seguimiento
- **Reglas:** el banner aparece mientras haya un pedido que no esté finalizado o cancelado

### C5 Para ti (publicidad tipo red social)

- **Muestra:** publicaciones con imagen, texto, logo y nombre del negocio, contador de me gusta y comentarios
- **Acciones:** dar **me gusta**, **comentar**, **compartir**, **seguir** o dejar de seguir al negocio, ir al negocio, 💡 reportar publicación o comentario
- **Reglas:**
  - El feed mezcla negocios que **sigue** con otros **según sus gustos**, estilo TikTok
  - 💡 Los gustos se calculan con pedidos, búsquedas, me gusta y negocios seguidos
  - Los comentarios tienen límite de longitud y pasan por moderación 💡
  - Un negocio suspendido o bloqueado deja de aparecer
  - **Seguir** funciona como favoritos y alimenta el filtro "favoritos" de Negocios

### C6 Publicación compartida (enlace)

- **Muestra:** si el destinatario **tiene la app**, abre la publicación dentro de ella. Si **no la tiene**, una página web con **solo imagen, comentario y nombre de la empresa**
- **Acciones:** abrir en la app o descargarla
- **Reglas:** la página web pública no pide inicio de sesión ni muestra seguidores, comentarios ni datos del cliente que compartió

### C7 Negocios

- **Muestra:** lista de negocios con logo, nombre, calificación, distancia, abierto o cerrado, tiempo estimado y **"envío desde X"**
- **Acciones:** buscar por **nombre**, filtrar por **tipo**, **abiertos/cerrados**, **cercanía**, **calificación** y **favoritos**, abrir un negocio, ir al panel Navegar
- **Reglas:**
  - Orden por defecto: cercanía
  - Un negocio fuera de cobertura no aparece
  - 💡 Se muestra una etiqueta "Por encargo" si el negocio trabaja solo en esa modalidad

### C8 Búsqueda por características

- **Muestra:** un selector **Negocios / Productos**. En modo productos: foto, nombre, **negocio**, **precio** y disponibilidad
- **Acciones:** escribir, ir directo al **producto**, entrar al **negocio**
- **Reglas:**
  - Busca por nombre, categoría, marca y características (por ejemplo "pollo" devuelve "pollo 14 piezas")
  - Los productos agotados no aparecen
  - 💡 Filtros por tipo de comida y rango de precio

### C9 Navegar (mapa)

- **Muestra:** mapa en tiempo real con la ubicación del cliente y los negocios con su **nombre**
- **Acciones:** tocar un negocio (mini ficha, ir al negocio), recentrar
- **Reglas:**
  - Si el cliente tiene **Tupiza En Línea**, se redirige a su navegación en tiempo real
  - Sin permiso de ubicación, se pide el permiso y se explica para qué se usa
  - 💡 Los negocios cerrados se ven en gris

### C10 Negocio (perfil y catálogo)

- **Muestra:** logo, nombre, calificación, horario, estado abierto/cerrado, **tiempo estimado de delivery**, **"envío desde X"**, catálogo por categorías, 💡 reseñas recientes
- **Acciones:** seguir, abrir un producto, agregar al carrito
- **Reglas:**
  - Si el negocio tiene **control de cantidad**, se ve cuántas unidades quedan
  - Si el negocio está **cerrado**, se ve el catálogo pero no se puede pedir
  - En modalidad **por encargo** se avisa: "El repartidor confirmará la disponibilidad antes del cobro"

### C11 Detalle de producto

- **Muestra:** foto, nombre, descripción, **precio**, **nombre del negocio**, cantidad disponible (si hay control), 💡 variantes y extras
- **Acciones:** elegir cantidad, 💡 escribir nota especial, agregar al carrito
- **Reglas:** la cantidad máxima es la disponible; al llegar a 0 el producto desaparece

### C12 Carrito

- **Muestra:** productos, cantidades, notas, subtotal
- **Acciones:** cambiar cantidades, quitar, vaciar, continuar al pedido
- **Reglas:**
  - **Un solo negocio por carrito** (pedidos multinegocio están pospuestos). Al agregar de otro negocio se pregunta si vaciar el carrito
  - Al abrirlo se revalidan precios y disponibilidad
  - Si el negocio cierra, se avisa y no se puede continuar

### C13 Confirmar pedido

- **Muestra:** tipo de pedido, dirección, **envío desde X**, tiempo estimado, resumen de productos, total estimado, 💡 notas para el repartidor
- **Acciones:** elegir **Delivery** o **Recojo en local**, elegir dirección (ubicación actual, guardada o punto en el mapa), enviar el pedido
- **Reglas:**
  - Las opciones dependen de la modalidad del negocio: con confirmación (Delivery y Recojo) o por encargo (solo Delivery por encargo)
  - **No se cobra todavía**: el pedido queda `PENDIENTE_NEGOCIO` (flujos A y B) o `PENDIENTE_REPARTIDOR` (flujo C)
  - Una vez enviado, la **dirección ya no se edita**
  - 💡 Máximo 2 pedidos activos a la vez

### C14 Seguimiento del pedido

- **Muestra:** estado actual con **tiempo estimado**, línea de estados según el flujo, **datos del repartidor** (foto, nombre, móvil, correo, vehículo y **empresa de delivery**), **mapa en tiempo real** desde `EN_CAMINO`
- **Acciones:** cancelar, reportar un problema, 💡 llamar al repartidor
- **Reglas:** lo que puede hacer depende del estado (tabla siguiente)

| Estado (flujo A)                                    | Qué ve                                                | Qué puede hacer                                  |
| --------------------------------------------------- | ----------------------------------------------------- | ------------------------------------------------ |
| `PENDIENTE_NEGOCIO`                                 | "Esperando confirmación del negocio"                  | Cancelar sin costo                               |
| `BUSCANDO_REPARTIDOR`                               | "Buscando repartidor"                                 | Cancelar sin costo                               |
| `ESPERANDO_PAGO`                                    | Datos del repartidor, monto exacto del envío y dos QR | Aceptar y pagar, cancelar sin costo              |
| `PAGO_POR_CONFIRMAR`                                | "Esperando confirmación del pago"                     | Cancelar (**sin devolución**)                    |
| `EN_COLA` / `EN_PREPARACION` / `LISTO_PARA_RECOGER` | Estado del pedido                                     | Cancelar (**sin devolución**), reportar problema |
| `EN_CAMINO`                                         | Mapa en tiempo real                                   | Reportar problema                                |
| `LLEGO_AL_CLIENTE`                                  | "Tu pedido llegó"                                     | Intercambiar códigos                             |
| `VERIFICANDO_ENTREGA`                               | Código propio y campo del código del otro             | Ingresar código                                  |
| `ENTREGADO`                                         | "Califica tu pedido"                                  | Calificar, reportar problema                     |

### C15 Pago

- **Muestra:** monto **exacto** del envío con la empresa asignada, dos tarjetas de pago y un contador de tiempo
  - **Pagar al negocio:** QR del negocio y monto de productos
  - **Pagar al repartidor:** QR del repartidor y monto del envío
- **Acciones:** **Aceptar y pagar**, 💡 subir captura del comprobante, marcar **"Ya pagué"** en cada tarjeta, cancelar sin costo si no acepta el monto
- **Reglas:**
  - Flujo B: solo el QR del negocio. Flujo C: solo el QR del repartidor (productos + envío)
  - Cada pago tiene su estado: pendiente, por confirmar, confirmado, rechazado (con motivo)
  - Si un pago es rechazado, vuelve a pendiente
  - El tiempo límite de pago es 10 min (configurable) y al vencer pasa a `CANCELADO_POR_NO_PAGO`
  - El pedido pasa a cola cuando **todos** los pagos están confirmados

### C16 Aprobar cambios (flujo C)

- **Muestra:** qué productos están disponibles y cuáles no, **precio final**, **evidencia** (foto del ticket o foto del producto con su precio), diferencia respecto al catálogo
- **Acciones:** **aceptar** (pasa al pago) o **rechazar**, 💡 reportar sobreprecio
- **Reglas:**
  - Tiempo límite: 5 min (configurable)
  - Si rechaza, queda `CANCELADO_SIN_COSTO` o `CANCELADO_CON_TARIFA_VIAJE` según la configuración de la empresa
  - Si hay tarifa de viaje, se muestra el monto **antes** de que confirme el rechazo

### C17 Verificación de entrega

- **Muestra:** **su código** y un campo para el **código del otro** (repartidor, o negocio en recojo)
- **Acciones:** mostrar su código, ingresar el del otro
- **Reglas:**
  - Cada parte ingresa el código de la otra y el sistema compara
  - 💡 El código solo se puede ingresar si el repartidor está cerca del punto de entrega
  - 💡 Máximo 3 intentos, luego `CODIGO_NO_COINCIDE`
  - Si no coinciden, se registra un llamado de atención y se revisa con el historial de ubicación

### C18 Calificación

- **Muestra:** quiénes se califican según el flujo
- **Acciones:** 💡 estrellas de 1 a 5 y comentario opcional
- **Reglas:**
  - Flujos A: negocio y repartidor. Flujo B: solo negocio. Flujo C: repartidor y, opcional, negocio
  - 💡 Plazo de 72 h. Vencido, el pedido pasa a `FINALIZADO` sin calificación
  - 💡 La calificación no se edita

### C19 Mis pedidos

- **Muestra:** historial con estado, negocio, fecha y total. En el detalle: productos, **montos pagados a cada parte**, comprobantes, historial de estados, repartidor y empresa
- **Acciones:** filtrar por estado, fecha y negocio, 💡 **repetir pedido**, reportar problema
- **Reglas:** los pedidos cancelados también se muestran con su motivo

### C20 Reportar problema y devoluciones

- **Muestra:** motivos (pedido incompleto o equivocado, demora excesiva, repartidor no llegó, sobreprecio, otro), evidencia, estado de la incidencia (abierta, en revisión, resuelta)
- **Acciones:** crear la incidencia con fotos y descripción, seguir su estado, y si hay devolución: indicar dónde recibirla (QR o cuenta), ver monto y plazo, **"Recibí mi devolución"**, **disputar**
- **Reglas:**
  - 💡 Se puede reportar hasta 48 h después de la entrega
  - Si la causa es del cliente, no hay devolución y la incidencia se cierra con explicación
  - Si el responsable no devuelve a tiempo, el cliente ve que la incidencia fue escalada
  - 💡 Si no responde en 72 h tras la devolución, se da por confirmada

### C21 Notificaciones

- **Muestra:** lista de avisos recientes
- **Acciones:** abrir el pedido o publicación relacionada, 💡 activar o desactivar tipos de aviso
- **Reglas:** eventos y destinatarios en la sección 18

### C22 Cuenta restringida

- **Muestra:** motivo de la restricción (bloqueo o deuda de tarifa de viaje) y cómo resolverla
- **Reglas:** con tarifa de viaje pendiente, el cliente **no puede hacer pedidos nuevos** hasta pagarla 💡

---

## 14. Módulo Negocio: detalle por pantalla (web + app móvil)

### N1 Acceso y primer ingreso

- **Muestra:** inicio de sesión con la cuenta creada por el **admin del sistema**
- **Acciones:** iniciar sesión, recuperar contraseña, 💡 cambiar la contraseña temporal en el primer ingreso
- **Reglas:**
  - Un negocio **sin verificar** (AS3) o **suspendido** no es visible para los clientes
  - Un negocio suspendido ve el motivo y los pasos para regularizarse

### N2 Perfil del negocio

- **Muestra y edita:**
  - Nombre, logo, descripción, categoría, teléfono
  - **Ubicación X,Y** en el mapa
  - **Horarios** por día
  - **QR de cobro** propio
  - Marca **"Emite comprobante o ticket"** (para el control de precio del flujo C)
  - **Empresa de delivery preferida** (opcional)
- **Acciones:** guardar cambios, subir logo y fotos
- **Reglas:**
  - Sin **QR de cobro** el negocio no puede recibir pedidos
  - Cambiar la ubicación afecta el cálculo de envíos de pedidos nuevos
  - Si elige una empresa preferida, los pedidos del negocio se ofrecen **solo a repartidores de esa empresa**; sin elección, a todas las empresas cercanas
  - 💡 Límite de tamaño y formato de imágenes

### N3 Catálogo

- **Muestra:** categorías y productos con foto, precio, estado y cantidad
- **Acciones:**
  - Crear, editar, ocultar y reordenar categorías
  - Crear, editar, 💡 duplicar, ocultar y archivar productos
  - Por producto: nombre, descripción, foto, precio, categoría, tipo de comida, 💡 variantes y extras
  - 💡 Importar el catálogo desde Excel
- **Reglas:**
  - El precio debe ser mayor que 0
  - El **nombre** del producto es lo que usa la búsqueda por características, así que conviene incluir marca, tamaño y presentación (por ejemplo "Pollo 14 piezas")
  - Un producto con pedidos previos se **archiva**, no se elimina

### N4 Control de cantidad

- **Muestra:** por producto, si tiene control de cantidad por día y cuántas unidades quedan
- **Acciones:** activar o desactivar el control, fijar la cantidad diaria, ajustar manualmente
- **Reglas:**
  - **Con control:** el cliente ve cuántas hay. Al llegar a **0** el producto desaparece
  - **Sin control:** aparece siempre, salvo que el negocio lo oculte
  - 💡 La cantidad se **reserva al enviar el pedido** y se libera si se rechaza, expira o se cancela antes de pagar
  - 💡 La cantidad se reinicia cada día a una hora configurable
  - En modalidad **por encargo** no se descuenta cantidad, porque el negocio no interviene en el pedido

### N5 Modalidad y horarios

- **Muestra:** interruptores de modalidad y horarios
  - **Con confirmación:** delivery (flujo A) y recojo en local (flujo B)
  - **Por encargo:** flujo C
- **Acciones:** activar o desactivar cada modalidad, definir horarios por modalidad, **abrir o cerrar manualmente**, pausar temporalmente
- **Reglas:**
  - La **define el negocio** y puede cambiarla
  - 💡 Puede combinarlas por horario, por ejemplo con confirmación en su horario de atención y por encargo fuera de él
  - Fuera de horario de ambas modalidades, el negocio se ve como cerrado

### N6 Pedidos entrantes (flujos A y B)

- **Muestra:** alerta **sonora** y notificación, con tipo de pedido (delivery o recojo), productos, notas, total de productos y **contador de tiempo** para responder
- **Acciones:** **aceptar** (indicando el tiempo de preparación) o **rechazar** (con motivo: sin stock, cerrado, muy ocupado, otro)
- **Reglas:**
  - Tiempo para responder: 5 min (el negocio lo ajusta dentro de los límites del sistema)
  - Sin respuesta, pasa a `EXPIRADO` y el cliente es avisado
  - Al aceptar un **delivery** se inicia la búsqueda de repartidor. Al aceptar un **recojo** pasa directo al pago
  - El motivo del rechazo es obligatorio y queda en el historial

### N7 Pedidos en curso

- **Muestra:** tablero con columnas **Por confirmar pago**, **En cola**, **En preparación** y **Listo**. Cada tarjeta muestra el repartidor asignado (foto, nombre, vehículo, empresa) y si va al negocio, está en el negocio o ya recogió
- **Acciones:** **confirmar** o **rechazar** el pago de productos (viendo el comprobante), **iniciar preparación**, **marcar listo**, en recojo: verificar con el cliente
- **Reglas:**
  - El negocio confirma **solo su parte** del pago (productos); el envío lo confirma el repartidor
  - No se puede preparar sin pago confirmado
  - Si el cliente cancela un pedido ya pagado, el negocio recibe el aviso y conserva su cobro
  - El tiempo para confirmar un pago es 5 min; si no lo hace, se alerta al admin

### N8 Entrega

- **Flujo A:** el repartidor marca "recogí" y el negocio ve el cambio de estado
- **Flujo B:** el negocio verifica con el cliente usando el **intercambio de códigos**
- **Reglas:**
  - En recojo, si el cliente no llega en el tiempo límite (30 min tras estar listo), pasa a `NO_RECOGIDO`
  - Si los códigos no coinciden, se registra un llamado de atención

### N9 Detalle de pedido

- **Muestra:** productos, montos, notas, tipo de pedido, estado, historial de estados con hora, repartidor y empresa, comprobante del pago
- **Acciones:** volver al tablero, 💡 imprimir comanda
- **Reglas:** el negocio **no ve la dirección exacta** ni el celular del cliente (sección 18)

### N10 Historial de pedidos

- **Muestra:** lista con filtros por fecha, tipo de pedido, estado y repartidor
- **Acciones:** abrir el detalle, 💡 exportar a Excel
- **Reglas:** incluye pedidos cancelados, rechazados y expirados con su motivo

### N11 Publicidad ("Para ti")

- **Muestra:** publicaciones propias con me gusta, comentarios y seguidores, y un contador **"X de 3 imágenes hoy"**
- **Acciones:** crear publicación (imagen y texto), editar, eliminar, 💡 responder comentarios, 💡 programar
- **Reglas:**
  - **Máximo 3 imágenes por día**
  - El contador se reinicia a medianoche
  - El admin puede ocultar una publicación y el negocio recibe el motivo
  - 💡 Límite de tamaño y formato de imagen

### N12 Reseñas

- **Muestra:** calificación promedio y lista de calificaciones recibidas
- **Acciones:** 💡 responder, 💡 reportar una reseña abusiva
- **Reglas:** el negocio no puede editar ni borrar reseñas

### N13 Reportes

- **Muestra:** ventas por **día**, por **producto** y por **hora pico**, por **tipo de pedido** (delivery y recojo) y por **repartidor**, **cuánto ganó por día y por mes**, **clientes recurrentes**
- **Acciones:** filtrar por fechas, 💡 exportar
- **Reglas:** los pedidos cancelados por el cliente después de pagar cuentan como venta; los cancelados con devolución, no

### N14 Comisiones 💡

- **Muestra:** comisión generada, saldo pendiente, historial y estado (al día o en mora)
- **Acciones:** consultar, 💡 subir comprobante de pago a la plataforma
- **Reglas:** una mora prolongada puede suspender el negocio (AS11)

### N15 Devoluciones e incidencias

- **Muestra:** incidencias abiertas contra el negocio (cancelación después del pago, reclamo de pedido incompleto), con monto, plazo y datos del cliente
- **Acciones:** devolver, **subir el comprobante**, responder a un reclamo
- **Reglas:**
  - Plazo para devolver: 24 h (configurable)
  - Vencido el plazo, la incidencia escala al admin, se sanciona y los productos dejan de mostrarse hasta que devuelva
  - Cada devolución queda con comprobante y confirmación del cliente

### N16 Notificaciones y ajustes

- **Muestra:** avisos de nuevos pedidos, pagos por confirmar y devoluciones; ajustes de sonido
- **Reglas:** 🔮 cuentas de personal (cajero, gerente) y varias sucursales quedan para una versión posterior

---

## 15. Módulo Repartidor: detalle por pantalla (app móvil)

### R1 Registro

- **Muestra:** formulario con nombres, apellidos, celular (con OTP), correo (con confirmación), **foto obligatoria**, **licencia** (número, foto, vencimiento), **vehículos** (tipo, placa, marca y modelo, foto), **empresa de delivery** y **QR de cobro**
- **Acciones:** registrarse, elegir la empresa (lista o **código de invitación**), enviar a verificación
- **Reglas:**
  - La cuenta queda **pendiente de aprobación** y no puede conectarse
  - Si la empresa lo **rechaza**, ve el motivo y puede corregir y reenviar
  - Se necesita al menos un vehículo registrado
  - Sin **QR de cobro** no puede recibir pedidos

### R2 Perfil, vehículos y documentos

- **Muestra:** datos, vehículos (con cuál trabaja), documentos con su **fecha de vencimiento**
- **Acciones:** editar datos, agregar o editar vehículos, **elegir el vehículo activo**, renovar documentos
- **Reglas:**
  - Se puede tener **más de un vehículo**, pero **uno solo activo** a la vez
  - 💡 Aviso 30 días antes de que venza la licencia
  - Un documento vencido impide conectarse

### R3 Inicio y conexión

- **Muestra:** botón **Conectarse / Desconectarse**, vehículo activo, resumen del día (pedidos y ganancia), banner del pedido activo
- **Acciones:** conectarse, desconectarse, cambiar de vehículo
- **Reglas:**
  - Para conectarse debe estar **aprobado**, con documentos vigentes, ubicación activa y vehículo activo
  - Con un pedido activo **no puede desconectarse**
  - La ubicación se envía mientras esté conectado

### R4 Repartidores conectados

- **Muestra:** lista y mapa de **todos los repartidores conectados**, de todas las empresas: nombre, empresa, vehículo y estado (libre o en servicio)
- **Reglas:** 💡 se muestra una ubicación aproximada, no la exacta

### R5 Pedidos disponibles

- **Muestra:** lista en tiempo real con el negocio, **de dónde y a dónde**, distancia, tipo (con negocio afiliado o por encargo), envío que cobraría y tiempo estimado
- **Acciones:** filtrar por fecha, negocio y tipo, abrir el detalle
- **Reglas:**
  - Solo aparecen pedidos **cercanos** de repartidores conectados
  - 💡 El radio se amplía a los 3 y 6 min si no hay quien acepte
  - Si el negocio eligió una **empresa preferida**, solo la ven repartidores de esa empresa
  - Hay un tiempo límite para aceptar; si otro lo tomó antes, se avisa

### R6 Detalle del pedido disponible

- **Muestra:** quién lo pide, negocio, dirección de recojo y de entrega, **mapa** con la ruta, **cómo llegar al negocio**, tipo de pedido, productos, envío (tarifa de su empresa) y su ganancia
- **Acciones:** **aceptar** o **rechazar**
- **Reglas:** al aceptar queda **asignado** y el pedido pasa a `ESPERANDO_PAGO`; el primero en aceptar se queda con el pedido

### R7 Pedido activo (flujo A)

- **Muestra:** línea de tiempo con la acción que corresponde a cada estado
- **Reglas:** no se puede avanzar fuera de orden

| Estado                       | Acción del repartidor                                                  |
| ---------------------------- | ---------------------------------------------------------------------- |
| `ESPERANDO_PAGO`             | Esperar el pago del cliente                                            |
| `PAGO_POR_CONFIRMAR`         | **Confirmar** o **rechazar** el pago del envío (viendo el comprobante) |
| `EN_COLA` / `EN_PREPARACION` | Ir hacia el negocio                                                    |
| `LISTO_PARA_RECOGER`         | **Llegué al negocio** y luego **Recogí el pedido**                     |
| `EN_CAMINO`                  | Navegar hacia el cliente                                               |
| `LLEGO_AL_CLIENTE`           | **Llegué con el cliente** (ver R10)                                    |
| `VERIFICANDO_ENTREGA`        | Intercambiar códigos (ver R11)                                         |

- **Reglas adicionales:**
  - 💡 "Llegué al negocio" y "Llegué con el cliente" requieren estar cerca del punto
  - Puede **cancelar** con motivo obligatorio: genera incidencia, sanción y devolución del envío según la sección 5.6

### R8 Pedido por encargo (flujo C)

- **Muestra y permite:**
  1. **Consultar al negocio** qué hay disponible
  2. **Reportar** por producto: disponible o no, cantidad y precio
  3. Adjuntar **evidencia**: foto del ticket (negocio que emite comprobante) o foto del producto con el precio (negocio informal)
  4. Enviar al cliente y **esperar su aprobación**
  5. **Confirmar el pago** (productos + envío) en su QR
  6. **Comprar**, y marcar "Recogí el pedido"
- **Reglas:**
  - Tiempo para consultar al negocio: 10 min (configurable)
  - El sistema compara con el **catálogo** y marca diferencias mayores a la tolerancia (💡 10%)
  - **No puede comprar** antes de que el pago esté confirmado
  - Si no hay nada disponible, pasa a `NADA_DISPONIBLE`
  - Si el cliente rechaza, queda `CANCELADO_SIN_COSTO` o `CANCELADO_CON_TARIFA_VIAJE`

### R9 Navegación

- **Muestra:** mapa con la ruta, primero **hacia el negocio** y luego **hacia el cliente**
- **Acciones:** iniciar navegación, 💡 abrir la ruta en Tupiza En Línea u otra app de mapas
- **Reglas:** la ubicación se registra durante todo el recorrido (sirve de evidencia en incidencias)

### R10 Llegada con el cliente

- **Muestra:** temporizador de espera y botón **Llamar al cliente**
- **Acciones:** llamar, esperar más, **cancelar y quedarme con el pedido**
- **Reglas:**
  - Debe **llamar cada 3 minutos** (recordatorio a los 3:00 y 6:00)
  - Espera máxima: **6 minutos**
  - Pasados los 6 min elige: **esperar más** o **cancelar y quedarse con el pedido** (`CLIENTE_AUSENTE`, sin devolución)
  - No puede cancelar antes de los 6 min
  - Cada llamada queda registrada con hora y duración 💡

### R11 Verificación de entrega

- **Muestra:** su código y un campo para el **código del cliente**
- **Acciones:** mostrar su código, ingresar el del cliente
- **Reglas:** igual que C17: validación de ubicación 💡, 3 intentos 💡, y si no coinciden, llamado de atención y revisión con el historial de ubicación

### R12 Calificar

- **Muestra:** negocio y cliente
- **Acciones:** calificación **positiva o negativa**, comentario (💡 obligatorio si es negativa)
- **Reglas:** una calificación negativa al cliente cuenta para la detección de abuso (AS15)

### R13 Mis pedidos

- **Muestra:** pestañas **Disponibles** y **Realizados hoy**, con detalle de cada uno
- **Acciones:** filtrar por **fecha**, **negocio** y **tipo**
- **Reglas:** incluye pedidos cancelados y con incidencia

### R14 Ganancias

- **Muestra:** ganancias por pedido, día, semana y mes, y envíos cobrados
- **Acciones:** filtrar por período
- **Reglas:** 🔮 si se habilita efectivo, se muestra el **efectivo por rendir**

### R15 Incidencias, devoluciones y sanciones

- **Muestra:** incidencias en las que participa, llamados de atención y sanciones recibidas
- **Acciones:** si le toca devolver: ver monto, plazo y datos del cliente, **subir el comprobante**; 💡 apelar una sanción
- **Reglas:** vencido el plazo de devolución, la cuenta se **bloquea** hasta devolver

### R16 Notificaciones y ajustes

- **Muestra:** avisos de nuevos pedidos, pagos por confirmar, documentos por vencer y comunicados de su empresa
- **Acciones:** ajustar sonido, cerrar sesión

---

## 16. Admin de empresa de delivery: detalle por pantalla (web)

**Alcance:** solo ve **sus** repartidores y los pedidos de ellos. Opera con **una cuenta de administrador** (sin usuarios internos).

### AE1 Dashboard

- **Cubre:** E23
- **Muestra:** repartidores conectados y en servicio, pedidos del día (en curso, entregados, cancelados), tiempo promedio de entrega, comisión pendiente, alertas activas
- **Acciones:** abrir cualquier tarjeta para ver su detalle, filtrar por fecha
- **Reglas:** los datos se actualizan en tiempo real

### AE2 Perfil de la empresa

- **Cubre:** E1
- **Muestra y edita:** nombre, logo, contacto y zonas donde opera (de las zonas habilitadas por el sistema)
- **Reglas:** el **nombre y el logo** son lo que ve el cliente cuando le asignan un repartidor de esta empresa

### AE3 Repartidores

- **Cubre:** E3, E5, E6
- **Muestra:** lista con búsqueda y filtros por estado (conectado, en servicio, desconectado, suspendido), calificación y vehículo
- **Acciones:** abrir la ficha, **suspender**, **bloquear**, **reactivar**, **generar el código o enlace de invitación** (copiar, activar o desactivar, 💡 compartir por WhatsApp)
- **Reglas:**
  - Los repartidores se afilian instalando la app y registrándose con el código o enlace de la empresa
  - Suspender o bloquear **desconecta** al repartidor y le impide recibir pedidos
  - Si tiene un pedido activo, se pide confirmación y se ofrece reasignar

### AE4 Verificación de repartidores

- **Cubre:** E4
- **Muestra:** solicitudes pendientes con foto, identidad, licencia y vehículos
- **Acciones:** **aprobar** o **rechazar** (con motivo obligatorio)
- **Reglas:**
  - Un repartidor no puede conectarse hasta ser aprobado
  - El rechazado ve el motivo, corrige y vuelve a enviar

### AE5 Ficha del repartidor

- **Cubre:** E5, E7, E22
- **Muestra:** datos, vehículos, **documentos con vencimiento**, calificaciones, historial de pedidos, ganancias, **historial de llamados de atención y sanciones**
- **Acciones:** suspender, bloquear, aplicar un llamado de atención
- **Reglas:** 💡 alerta 30 días antes del vencimiento de la licencia y del seguro; con un documento vencido, no puede conectarse

### AE6 Monitoreo en vivo

- **Cubre:** E8, E11
- **Muestra:** mapa con los repartidores (color por estado: libre, en servicio, detenido) y sus pedidos, con panel lateral y filtros
- **Acciones:** abrir un repartidor o pedido, ver su recorrido, filtrar
- **Reglas:** 💡 alertas cuando un repartidor está **detenido** más de X minutos, un pedido está **demorado** o **no tiene repartidor**; los umbrales los configura la empresa

### AE7 Pedidos y reasignación

- **Cubre:** E9, E10
- **Muestra:** lista con filtros por fecha, estado, repartidor, negocio y tipo. En el detalle: **historial de estados con hora**, ubicación durante el recorrido, códigos ingresados y **llamadas registradas**
- **Acciones:** **reasignar** el pedido a otro repartidor disponible y cercano, indicando el motivo
- **Reglas:**
  - Al reasignar, el cliente recibe aviso del nuevo repartidor
  - Si el repartidor anterior ya cobró el envío, se abre una devolución según la sección 5.6
  - Quedan registrados quién reasignó y por qué

### AE8 Comunicación

- **Cubre:** E12, E25
- **Muestra:** chat y llamada con un repartidor en servicio, desde el monitoreo o el pedido; y comunicados
- **Acciones:** escribir o llamar, enviar un **comunicado** (título, mensaje, destinatarios: todos o seleccionados)
- **Reglas:** los comunicados llegan como notificación a la app del repartidor

### AE9 Tarifario

- **Cubre:** E13, E14
- **Muestra y edita:**
  - **Base:** monto por los primeros X km y monto por cada kilómetro adicional (ejemplo: 3 por 3 km y +1 por km extra)
  - **Recargos:** por horario, lluvia, feriado o alta demanda (💡 activación manual)
  - Vigencia e historial de cambios
- **Acciones:** guardar, activar o desactivar recargos, 💡 simular la tarifa para una distancia
- **Reglas:**
  - Los cambios aplican a pedidos **nuevos**
  - Debe respetar el **mínimo y máximo por zona** que fija el sistema (AS8)
  - Es la base del **"envío desde X"** que ve el cliente

### AE10 Configuración de la empresa

- **Cubre:** E15
- **Muestra y edita:** **tarifa de viaje en vano** (activar o no, y monto) y tiempos de su empresa: búsqueda de repartidor y consulta al negocio en el flujo C
- **Reglas:** los valores deben estar dentro del mínimo y máximo del sistema; los cambios aplican a pedidos nuevos

### AE11 Finanzas

- **Cubre:** E16, E17
- **Muestra:** ganancias por repartidor y de la empresa (día, semana, mes), envíos cobrados, y la **comisión adeudada** a la plataforma con saldo, período, estado e historial
- **Acciones:** filtrar, **subir el comprobante** de pago de la comisión, exportar 💡
- **Reglas:** la mora puede llevar a la suspensión de la empresa (AS11)

### AE12 Control de efectivo 🔮

- **Cubre:** E19
- **Muestra:** efectivo cobrado por repartidor, rendiciones pendientes
- **Reglas:** solo se activa si se habilita el pago en efectivo (sección 10)

### AE13 Calidad e incidencias

- **Cubre:** E20, E21, E22
- **Muestra:** calificaciones de sus repartidores y la **bandeja de incidencias** contra ellos, con evidencia: llamadas, historial de ubicación, códigos y fotos
- **Acciones:** archivar, **llamado de atención**, **suspender**, **bloquear**, **escalar** al admin del sistema, seguir devoluciones pendientes
- **Reglas:**
  - Aplica la **escalera de sanciones**: aviso, llamado de atención formal, suspensión temporal, bloqueo
  - Una devolución vencida de su repartidor se resuelve con prioridad
  - Cada decisión queda en el historial del repartidor

### AE14 Reportes

- **Cubre:** E23, E24
- **Muestra:** pedidos, entregas, cancelaciones y tiempo promedio; **horas pico**, **zonas de mayor demanda** (mapa de calor 💡), **rendimiento por repartidor** (pedidos, tiempo promedio, calificación, cancelaciones)
- **Acciones:** filtrar por fechas, **exportar a Excel y PDF** 💡

---

## 17. Administración del sistema: detalle por pantalla (web)

**Alcance:** ve todo. Administra la plataforma y atiende los escalamientos. Sin soporte con tickets ni chat (AS24 descartada): los reclamos se atienden desde las incidencias.

### AS1 Dashboard global

- **Cubre:** S28
- **Muestra:** pedidos, comisiones generadas, tiempos de entrega, cancelaciones, usuarios activos, y alertas (mora, incidencias sin resolver)
- **Acciones:** filtrar por ciudad, empresa y período

### AS2 Empresas de delivery

- **Cubre:** S1
- **Muestra:** lista con estado, repartidores, pedidos y comisión pendiente
- **Acciones:** **crear** (datos, cuenta del administrador, ciudad y zonas, comisión), editar, **suspender o activar**, abrir la ficha
- **Reglas:** una empresa suspendida deja de recibir pedidos y sus repartidores se desconectan

### AS3 Negocios

- **Cubre:** S2, S3
- **Muestra:** lista con estado (pendiente de verificación, activo, suspendido)
- **Acciones:**
  - **Crear la cuenta** (datos básicos, contacto del dueño, contraseña temporal)
  - **Verificar** documentos y ubicación, y **activar**
  - Suspender o reactivar, ver pedidos y comisiones
- **Reglas:** el negocio carga su propio catálogo desde su panel; **no es visible** a los clientes hasta ser verificado

### AS4 Repartidores

- **Cubre:** S4
- **Muestra:** repartidores por **empresa** y por **negocio** donde han entregado, con estado y calificación
- **Acciones:** abrir la ficha, **bloquear en casos graves**
- **Reglas:** la gestión diaria es de la empresa; el sistema interviene en casos graves o escalados

### AS5 Clientes

- **Cubre:** S5
- **Muestra:** búsqueda, y por cliente: pedidos, cancelaciones, ausencias, **tarifa de viaje pendiente**, sanciones
- **Acciones:** **bloquear o desbloquear**, aplicar sanción
- **Reglas:** un cliente bloqueado no puede iniciar sesión ni hacer pedidos

### AS6 Personal y roles

- **Cubre:** S6
- **Muestra:** usuarios de la plataforma y su rol: **super admin, soporte, finanzas, moderador**
- **Acciones:** crear usuarios, asignar rol, desactivar, editar la **matriz de permisos**
- **Reglas:** solo el super admin gestiona usuarios; cada acción queda en la auditoría

### AS7 Ciudades y zonas

- **Cubre:** S7, S8
- **Muestra:** ciudades y, en un mapa, sus **zonas de cobertura**
- **Acciones:** crear una ciudad, **dibujar zonas** (polígonos), activar o desactivar, definir **horario de servicio**
- **Reglas:**
  - Se inicia con **Tupiza**, pero ciudad y zona son entidades del sistema para escalar a otras ciudades
  - Una dirección fuera de las zonas activas no puede pedir

### AS8 Configuración general

- **Cubre:** S9, S10, S11, S12, S13
- **Pestañas:**
  - **Tiempos:** valores por defecto, mínimos y máximos (aceptación del negocio, búsqueda de repartidor, pago, confirmación de pago, consulta en flujo C, retiro en recojo, devolución)
  - **Categorías:** de negocios y de productos o tipos de comida, que alimentan los filtros
  - **Tarifa de envío:** mínimo y máximo por zona
  - **Reglas:** tolerancia de precio del flujo C (💡 10%), plazo de devolución (💡 24 h), intentos de código (💡 3), radio de búsqueda
  - **Plantillas:** textos de notificaciones y textos legales
- **Reglas:** los límites son el techo y el piso dentro de los cuales la empresa y el negocio ajustan sus valores

### AS9 Sistema 🔮

- **Cubre:** S14, S31
- **Muestra:** versión mínima de las apps, modo mantenimiento, respaldos, registro de errores y estado del sistema
- **Acciones:** exigir actualización, activar mantenimiento con mensaje

### AS10 Comisiones

- **Cubre:** S15
- **Muestra y edita:** comisión por **negocio** y por **empresa**, con su tipo (**porcentaje** o **monto fijo**), valor, vigencia e historial
- **Reglas:**
  - La comisión al negocio se calcula sobre productos y la de la empresa, sobre el envío 💡
  - Solo se genera en pedidos **entregados**; un pedido cancelado por culpa del negocio o del repartidor no genera comisión
  - Es solo para **control y cobro**: la plataforma no maneja el dinero de los pedidos

### AS11 Cobros

- **Cubre:** S16, S17, S18, S19
- **Muestra:** saldos por período y por cuenta (pagado, pendiente, mora), pagos registrados, **deudas por devolución vencida**, 🔮 facturación
- **Acciones:** **registrar un pago** con comprobante, marcar mora, **suspender o reactivar**, 🔮 emitir factura
- **Reglas:** 💡 con mora prolongada, la suspensión es automática y se avisa antes; las deudas por devolución quedan registradas junto a las comisiones

### AS12 Monitoreo global de pedidos

- **Cubre:** S20
- **Muestra:** mapa y lista de todos los pedidos en vivo
- **Acciones:** filtrar por ciudad, empresa, negocio, estado y flujo; abrir el detalle
- **Reglas:** 💡 alertas de pedidos atascados (sin respuesta, sin repartidor, demorados)

### AS13 Incidencias y reclamos

- **Cubre:** S21
- **Muestra:** bandeja con tipo, partes, monto, estado y **evidencia** (ubicación, llamadas, códigos, fotos, comprobantes)
- **Acciones:** abrir, pedir más evidencia, **resolver** (archivar, sancionar, ordenar devolución), atender **disputas de devolución**
- **Reglas:**
  - La incidencia de un repartidor la ve primero su empresa; el sistema atiende negocios, clientes, empresas y escalamientos
  - Cada resolución queda registrada con quién decidió y por qué

### AS14 Sanciones y bloqueos

- **Cubre:** S22
- **Muestra:** sanciones por cuenta e historial
- **Acciones:** aplicar **aviso**, **llamado de atención formal**, **suspensión temporal** o **bloqueo** a un cliente, negocio, empresa o repartidor
- **Reglas:** la escalera es progresiva, aunque el admin puede saltar niveles en casos graves con justificación

### AS15 Detección de abuso 💡

- **Cubre:** S23
- **Muestra:** paneles de alertas:
  - **Clientes** con muchas cancelaciones o ausencias
  - **Repartidores** con precios sospechosos en el flujo C
  - Códigos que **no coinciden** con frecuencia
- **Acciones:** abrir la cuenta, aplicar una sanción
- **Reglas:** los umbrales son configurables

### AS16 Moderación de "Para ti"

- **Cubre:** S25
- **Muestra:** cola de publicaciones y comentarios **reportados**, y publicaciones recientes
- **Acciones:** **ocultar** o **eliminar**, avisar al negocio con el motivo, sancionar
- **Reglas:** se verifica el límite de **3 imágenes por día** por negocio

### AS17 Notificaciones masivas

- **Cubre:** S26
- **Muestra:** historial de envíos
- **Acciones:** crear un mensaje, elegir **canal** (push, SMS, WhatsApp), segmentar por ciudad y rol, programar
- **Reglas:** los canales con costo (SMS, WhatsApp) muestran un estimado antes de enviar 💡

### AS18 Cupones y promociones 🔮

- **Cubre:** S27
- **Muestra y permite:** crear cupones y promociones globales con vigencia, monto o porcentaje, y límite de uso
- **Reglas:** se define con detalle antes de construirlo

### AS19 Reportes

- **Cubre:** S29
- **Muestra:** reportes por **ciudad**, **empresa** y **negocio**
- **Acciones:** filtrar por período, **exportar** a Excel y PDF

### AS20 Auditoría

- **Cubre:** S30
- **Muestra:** registro de acciones de todos los admins: **quién, qué, cuándo**, valor anterior y nuevo
- **Acciones:** filtrar por usuario, acción y fecha
- **Reglas:** el registro **no se puede editar ni borrar**

---

## 18. Transversal: notificaciones, visibilidad de datos y validaciones

### 18.1 Notificaciones por evento

| Evento                                  | Destinatarios                         | Canal                            |
| --------------------------------------- | ------------------------------------- | -------------------------------- |
| Pedido nuevo (flujos A y B)             | Negocio                               | Push + sonido                    |
| Pedido nuevo disponible                 | Repartidores cercanos                 | Push + sonido                    |
| Pedido aceptado, rechazado o expirado   | Cliente                               | Push                             |
| Repartidor asignado                     | Cliente y negocio                     | Push                             |
| Pago por confirmar                      | Receptor (negocio o repartidor)       | Push + sonido                    |
| Pago confirmado o rechazado             | Cliente                               | Push                             |
| En preparación / listo para recoger     | Cliente (y repartidor al estar listo) | Push                             |
| En camino                               | Cliente                               | Push                             |
| Repartidor llegó                        | Cliente                               | Push + sonido                    |
| Cambios por aprobar (flujo C)           | Cliente                               | Push                             |
| Entrega verificada y pedir calificación | Cliente y repartidor                  | Push                             |
| Pedido cancelado                        | Todas las partes del pedido           | Push                             |
| Devolución pendiente o vencida          | Cliente, responsable y admin          | Push (💡 también SMS o WhatsApp) |
| Sanción o llamado de atención           | Afectado                              | Push                             |
| Documento por vencer                    | Repartidor y admin de su empresa      | Push                             |
| Comunicado de la empresa                | Sus repartidores                      | Push                             |
| Nueva publicación en "Para ti"          | Seguidores del negocio                | Push                             |
| Comisión vencida o mora                 | Negocio o empresa                     | Push (💡 y correo)               |

### 18.2 Visibilidad de datos entre partes

| Dato                                                                  | Cliente               | Negocio                                                    | Repartidor              | Admin de empresa                | Admin del sistema |
| --------------------------------------------------------------------- | --------------------- | ---------------------------------------------------------- | ----------------------- | ------------------------------- | ----------------- |
| Nombre del cliente                                                    | Propio                | ✔                                                          | ✔                       | ✔ (pedidos de sus repartidores) | ✔                 |
| Celular del cliente                                                   | Propio                | ✖                                                          | ✔ solo en pedido activo | ✔ (pedidos de sus repartidores) | ✔                 |
| Dirección exacta de entrega                                           | Propia                | ✖ 💡 (solo zona y distancia)                               | ✔ solo en pedido activo | ✔ (pedidos de sus repartidores) | ✔                 |
| Datos del repartidor (nombre, foto, móvil, correo, vehículo, empresa) | ✔ desde que se asigna | ✔ nombre, foto, vehículo y empresa                         | Propios                 | ✔ (los suyos)                   | ✔                 |
| Ubicación en tiempo real del repartidor                               | ✔ desde `EN_CAMINO`   | ✖ 💡 (solo su estado: en camino al negocio, en el negocio) | Propia                  | ✔ (los suyos)                   | ✔                 |
| Comprobantes de pago                                                  | Los suyos             | Solo el de productos                                       | Solo el de envío        | ✔ (pedidos de sus repartidores) | ✔                 |
| Evidencia de precio (flujo C)                                         | ✔                     | ✖                                                          | Propia                  | ✔ (pedidos de sus repartidores) | ✔                 |

### 18.3 Validaciones globales

- **Celular y correo:** formato válido y únicos por cuenta; el celular incluye código de país
- **Fotos:** tamaño y formato limitados; la **foto del repartidor** es obligatoria 💡 con el rostro visible
- **Precios y montos:** mayores que 0, con dos decimales
- **Ubicaciones:** dentro de una zona de cobertura activa
- **Códigos y OTP:** con vencimiento y límite de intentos
- **Sesión:** 💡 cierre por inactividad en los paneles web, y **una sola sesión activa** por repartidor

### 18.4 Permisos y aislamiento de datos

- **Cliente:** solo sus pedidos, direcciones y datos
- **Negocio:** solo su catálogo, sus pedidos y sus reportes
- **Repartidor:** solo pedidos disponibles cercanos y los asignados a él
- **Admin de empresa:** solo su flota y los pedidos de sus repartidores
- **Admin del sistema:** todo, limitado por el rol del usuario (super admin, soporte, finanzas, moderador)
- Toda acción administrativa queda en la **auditoría** (AS20)

---

## 19. Preguntas abiertas

Sin preguntas abiertas por ahora. Se resolvieron: modalidad del negocio (la define el negocio), "envío desde X" (confirmado), nombre del panel (**Para ti**) y funciones de los dos admins.

### Pendientes por decisión posterior

- Pedidos con **más de un negocio** (pospuesto, a analizar detalle de entrevista a un repartidor)
- Pago en **efectivo** (opciones en la sección 10, para que un cliente puede ir por un pedido con efectivo tiene que ten tener mas datos arpa mejor control como Binance )

---

## 20. Registro de avances

- [x] Cliente, negocio y repartidor definidos
- [x] Guía de estados por flujo
- [x] Modelo de pago, cancelaciones, tiempos y códigos
- [x] Comisiones y tarifa por distancia (por empresa de delivery)
- [x] Control de precio del flujo C y viaje en vano
- [x] Proceso de devolución por culpa del negocio o del repartidor
- [x] Asignación de pedidos confirmada
- [x] Nombre del panel de publicidad: **Para ti**
- [x] Modalidad del negocio definida por el negocio
- [x] Funciones definitivas del admin de empresa y del admin del sistema
- [ ] Decidir pago en efectivo
- [x] Detalle funcional por pantalla de cada módulo (secciones 13 a 17)
- [x] Notificaciones, visibilidad de datos y validaciones (sección 18)
- [ ] Modelo de datos
- [ ] Diseño visual de pantallas (maquetas)
