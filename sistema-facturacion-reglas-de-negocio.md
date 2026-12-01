# Reglas de negocio · Sistema de Facturación de Servicios

> Extraídas del repositorio `SistemaDeFacturacion` (aplicación Flask en Python sobre PostgreSQL). El proyecto numera sus reglas **RN-01 a RN-39**; la numeración es la suya. Cada regla se tomó de los comentarios y de los mensajes de error de los procedimientos almacenados (`database/02_procedimientos.sql`, `database/08_regimen_y_borradores.sql`, `database/analitica/02_procedimientos.sql`), del esquema (`database/01_esquema.sql`) y de los datos de ejemplo (`database/03_datos.sql`). Los datos entre paréntesis («Dato de ejemplo») son valores configurados en la base, no reglas fijas del código.

## 1 · Contexto

El sistema emite facturas de servicios a clientes: se registran clientes y servicios, se arma una factura en **borrador**, se **emite**, se cobra con **pagos** (abonos), se contabiliza, se cierra el periodo fiscal y se genera la estructura del comprobante (CFDI 4.0). Las reglas viven en la base de datos; si una falla, el procedimiento lanza un error con su código `RN-xx` y la operación completa se revierte. La API lo devuelve como HTTP 422.

**Roles de usuario** (cada empleado activo tiene una cuenta con el rol igual a su puesto):

| Rol | Qué puede hacer |
|---|---|
| Gerente | Todo: cancelaciones, cambios de precio con variación mayor a ±30 %, impuestos, cierres y alta de usuarios |
| Facturista | Crea, edita y emite facturas; cambia tarifas hasta ±30 % |
| Cajero | Registra pagos |
| Auxiliar | Solo consulta |

**Estados de una factura:** `BORRADOR → EMITIDA → PAGADA`, o `CANCELADA`. **Estados de un pago:** `APLICADO` o `CANCELADO`.

---

## 2 · Clientes

- **RN-01 · RFC válido.** La identificación fiscal (RFC) debe tener formato válido: 12 caracteres para personas morales y 13 para personas físicas.
- **RN-02 · RFC único.** No puede haber dos clientes con el mismo RFC.
- **RN-03 · Correo y apellido.** El correo electrónico debe ser válido. Una persona física (RFC de 13 caracteres) requiere apellido.
- **RN-38 · Régimen fiscal del cliente.** Cada cliente tiene un régimen fiscal (catálogo SAT). El régimen debe existir, estar activo y corresponder al tipo de persona del RFC (física, moral o ambas). Qué impuestos se retienen lo define el régimen del cliente, y la tasa es la propia del régimen si existe; si no, la general. Una excepción pactada con el cliente (`condiciones_cliente`) puede sustituir lo que dice el régimen. *(Dato de ejemplo: el régimen 626, Régimen Simplificado de Confianza, retiene ISR a 1,25 % en lugar del 10 % general.)*

## 3 · Catálogo de servicios y tarifas

- **RN-04 · Código y categoría.** El código del servicio es único; la categoría debe existir y estar activa.
- **RN-05 · Precio y unidad.** El precio debe ser mayor a cero y la unidad de medida debe ser válida (Servicio, Hora, Mes, Año o Evento).
- **RN-06 · Valor de la característica.** El valor asignado a una característica no puede ir vacío y debe respetar su tipo de dato: entero, decimal, SI/NO o fecha AAAA-MM-DD (o texto).
- **RN-07 · Precio nuevo.** Un cambio de precio base debe ser mayor a cero y distinto del actual.
- **RN-08 · Variación mayor a ±30 %.** Un cambio de precio con variación mayor a ±30 % solo lo autoriza un Gerente. Las facturas ya existentes conservan su precio unitario.
- **RN-09 · Baja y alta de servicios.** Un servicio no se desactiva si está en una factura en borrador (la baja es lógica, nunca se borra). Un servicio no se activa si su categoría está inactiva.
- **RN-25 · Quién cambia tarifas y auditoría.** Solo un Gerente o un Facturista cambia tarifas. Todo cambio de precio base queda registrado en `auditoria_tarifas` (por un disparador), con el empleado que lo hizo; si el cambio se hace fuera del procedimiento, el empleado queda vacío.
- **RN-31 · Asignación masiva, todo o nada.** La asignación masiva de características recibe un arreglo JSON con al menos una asignación. Cada elemento trae la característica, el valor y exactamente uno de estos destinos: el id del servicio, el código del servicio o la categoría (todos los servicios activos de la categoría). Si un valor viola RN-06, no se asigna ninguno.

## 4 · Facturas en borrador

- **RN-10 · Quién crea facturas y para quién.** El cliente debe existir y estar activo; el empleado debe estar activo y tener puesto de Facturista o Gerente.
- **RN-11 · Folio consecutivo.** El folio es consecutivo (`F-000001`, `F-000002`…), sin huecos ni duplicados (se asigna con bloqueo).
- **RN-12 · Solo el borrador se modifica.** Solo las facturas en estado BORRADOR se pueden modificar (agregar o quitar conceptos, aplicar descuentos o emitir).
- **RN-13 · Concepto válido.** El servicio debe existir y estar activo, la cantidad debe ser mayor a cero y el precio se toma del catálogo.
- **RN-14 · Descuento capturado.** El descuento que se captura en un renglón debe estar entre 0 y 50 % del importe del renglón.
- **RN-26 · Descuento automático.** Cada renglón queda con el mayor de tres descuentos: el capturado, el pactado con el cliente y el de volumen que corresponde a la cantidad del renglón. Cuando cambian las reglas, se puede volver a aplicar sobre un borrador. *(Datos de ejemplo: volumen de 10 piezas o más, 3 %; de 24 o más, 5 %; de 50 o más, 8 %; el descuento pactado con el cliente va de 0 a 50 % por restricción del esquema.)*
- **RN-15 · Totales.** `subtotal` = suma de los subtotales de los renglones; `impuestos` = IVA trasladado; `total` = subtotal + impuestos trasladados − retenciones.
- **RN-27 · Tasas vigentes.** Las tasas de impuestos son las vigentes en la fecha de emisión (o la de hoy, si es borrador), tomadas de `impuestos_historico`. Si no hay tasa de IVA vigente a esa fecha, se rechaza. Las retenciones de ISR e IVA se aplican según el régimen del cliente (RN-38) o la excepción pactada. El desglose queda en `factura_impuestos`. *(Dato de ejemplo: IVA 16 % vigente desde 2010; el 15 % anterior se conserva como historial.)*
- **RN-27 · Registrar una tasa nueva.** Solo un Gerente registra tasas de impuestos. La tasa debe expresarse como fracción entre 0 y 1 (16 % = 0,16). La nueva vigencia debe empezar después de la tasa abierta, que se cierra un día antes; no se reescribe el historial.
- **RN-39 · Depuración de borradores.** Un borrador que no se emitió en 24 horas (valor por omisión; el rango permitido es de 1 a 720 horas) se borra junto con sus renglones y su desglose de impuestos. Nunca toca facturas EMITIDA, PAGADA ni CANCELADA. La aplicación lo ejecuta cada vez que se crea un borrador y el Gerente puede lanzarlo a mano; los folios borrados se registran en DynamoDB.

## 5 · Emisión

- **RN-16 · Factura con contenido.** Para emitir, la factura debe tener al menos un concepto y un total mayor a cero.
- **RN-17 · Fechas.** La fecha de emisión es el momento de la emisión y el vencimiento es la emisión más los días de crédito, que deben estar entre 0 y 90.
- **RN-18 · Cliente moroso.** No se emite a un cliente que tenga facturas vencidas con saldo pendiente.
- **RN-28 · Póliza contable.** Cada evento (emisión, cobro, cancelación de cobro y cancelación de factura) genera una póliza con cargos y abonos que suman lo mismo; una póliza desbalanceada se rechaza.
  - Emisión: Clientes (más impuestos retenidos) = Ingresos + IVA.
  - Cobro: Caja o Bancos = Clientes.
  - Cancelación de factura o de cobro: póliza inversa de la original (si no hay póliza original, se rechaza).

## 6 · Cobranza

- **RN-19 · Quién cobra y qué.** Solo se abona a facturas EMITIDAS, y el empleado debe ser Cajero o Gerente.
- **RN-20 · Método de pago.** El método de pago debe existir y estar activo. *(Dato de ejemplo: «Cheque nominativo» está suspendido.)*
- **RN-21 · Monto.** El monto debe ser mayor a cero y no mayor al saldo pendiente. El saldo de una factura es su total menos los pagos APLICADOS.
- **RN-22 · Factura pagada.** Cuando el saldo llega a cero, la factura pasa a PAGADA.
- **RN-23 · Cancelar un pago.** Solo un Gerente cancela pagos (por ejemplo, un cheque rebotado o una captura errónea). El pago pasa a CANCELADO (no se borra) y, si la factura estaba PAGADA, regresa a EMITIDA. Un pago ya cancelado no se vuelve a cancelar.
- **RN-24 · Cancelar una factura.** Solo se cancela una factura EMITIDA, sin pagos APLICADOS (primero hay que cancelar los pagos), y la cancela un Gerente.

## 7 · Cierre fiscal y comprobante

- **RN-29 · Cierre fiscal.** Solo un Gerente hace el cierre, que puede ser DIARIO o MENSUAL. El periodo no puede ser futuro ni cerrarse dos veces. Se guarda una fotografía de las cifras del periodo (día calendario del centro de México).
- **RN-30 · Comprobante (CFDI 4.0).** Solo se genera el comprobante de facturas EMITIDA o PAGADA; el domicilio del cliente debe tener código postal; un comprobante ya TIMBRADO no se regenera. El timbrado con un proveedor autorizado (PAC) queda fuera del alcance del proyecto.

## 8 · Usuarios y seguridad

- **RN-32 · Alta de usuarios.** Solo un Gerente da de alta usuarios. Hay un usuario por empleado activo y el nombre de usuario es único (3 a 50 caracteres: letras minúsculas, números, punto y guion). La contraseña debe llegar ya como hash bcrypt o Argon2id, nunca en texto plano. El rol debe ser uno de los cuatro válidos. Esta regla también valida las acciones protegidas: el empleado debe estar activo, tener cuenta activa y un rol de los permitidos para esa acción.
- **RN-33 · Bloqueo por intentos.** Cinco intentos fallidos seguidos bloquean la cuenta 15 minutos. Un acceso correcto reinicia el contador. Una cuenta bloqueada no puede iniciar sesión.

## 9 · Analítica y sincronización (segunda base de datos)

- **RN-34 · Fecha de corte.** La fecha de corte de una fotografía (antigüedad de saldos) no puede ser futura.
- **RN-35 · Rotación.** La rotación de fotografías conserva al menos 30 días.
- **RN-36 · Todo o nada.** Una sincronización entre la base operativa (RDS 1) y la analítica (RDS 2) es todo o nada; si falla, no cambia ningún dato analítico y el error queda registrado.
- **RN-37 · Una a la vez.** Solo puede haber una sincronización en curso; si ya hay una, se rechaza la nueva (candado consultivo).

---

## 10 · Notas sobre la extracción

- Hay dos reglas distintas con el mismo número **RN-27** (consultar la tasa vigente y registrar una tasa nueva); las dejé como las numera el proyecto.
- La documentación del proyecto da cifras distintas del total de reglas: el README dice RN-01 a RN-39; el reporte de avance (`docs/REPORTE_AVANCE.md`) todavía dice RN-01 a RN-33 en varios lugares porque la revisión 2 agregó RN-38 y RN-39, y la parte de analítica agregó RN-34 a RN-37.
- Cada regla cita lo que dicen los comentarios y mensajes de error del código; no agregué reglas que el proyecto no tenga. Los detalles entre paréntesis marcados «Dato de ejemplo» salen de `database/03_datos.sql` y pueden cambiar sin tocar el código.
