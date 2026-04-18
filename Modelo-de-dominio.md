# Justificacion de Cambios 

1. Inclusión de AntecedentesFinancieros: Se creó esta nueva entidad asociada al Cliente para persistir los datos manuales (ingreso, antigüedad, deudas) necesarios para que el motor inteligente pueda generar ofertas sugeridas.

2. Modificación de Simulacion: Se agregó el atributo probabilidadAprobacion, ya que el nuevo flujo exige mostrar al cliente sus posibilidades de éxito antes de cursar la solicitud formal.

3. Inclusión de DocumentoSolicitud: A diferencia del contrato final, el nuevo requerimiento de captura digital (OCR) exige que los clientes suban documentos de respaldo (liquidaciones, cédula). Se creó esta clase para trazar el archivo y su estadoOCR (pendiente, extraído o fallido) dentro del flujo de la Solicitud.

# Modelo de dominio

```mermaid
classDiagram
class Cliente {
  +rut
  +nombre
  +email
  +celular
}

class AntecedentesFinancieros {
  +ingresoMensual
  +antiguedadLaboralMeses
  +deudaActual
  +fechaActualizacion
}

class CuentaBancaria {
  +banco
  +tipo
  +numero
  +titular
}

class Simulacion {
  +monto
  +plazoMeses
  +tasa
  +probabilidadAprobacion
  +fecha
}

class Solicitud {
  +fecha
  +montoSolicitado
  +canal
  +estado
}

class DocumentoSolicitud {
  +tipoDocumento
  +rutaArchivo
  +estadoOCR
  +fechaCarga
}

class EvaluacionRiesgo {
  +puntaje
  +decision
  +fecha
  +motivos
}

class Prestamo {
  +id
  +monto
  +tasaAnual
  +plazoMeses
  +fechaActivacion
  +estado
}

class DocumentoContrato {
  +tipo
  +uriPDF
  +hash
  +fechaEmision
  +firmaProveedor
  +firmaMetodo
  +firmaTimestamp
  +certificado
}

class Desembolso {
  +fecha
  +monto
  +confirmacion
}

class Cuota {
  +nro
  +vencimiento
  +capital
  +interes
  +estado
  +saldo
}

class Pago {
  +fecha
  +monto
  +codigoTx
  +autorizador
  +medio
}

class AvisoCobranza {
  +tipo
  +fechaEnvio
  +canal
}

class Tarifa {
  +tipo
  +valor
  +vigenciaDesde
  +vigenciaHasta
}

class ReglaAdmisibilidad {
  +codigo
  +descripcion
  +vigente
}

class ReglaRiesgo {
  +codigo
  +descripcion
  +vigente
}

Cliente "1" -- "0..1" AntecedentesFinancieros : posee
Cliente "1" -- "1..*" CuentaBancaria
Cliente "1" --> "0..*" Simulacion
Cliente "1" --> "0..*" Solicitud
Cliente "1" --> "0..*" Prestamo

Simulacion "1" --> "0..1" Solicitud : baseDe
Solicitud "1" --> "0..*" DocumentoSolicitud : adjunta
Solicitud "1" --> "1" EvaluacionRiesgo
Solicitud "0..1" --> "1" Prestamo : aprueba

EvaluacionRiesgo "1" --> "0..*" ReglaRiesgo : aplica
Solicitud "1" --> "0..*" ReglaAdmisibilidad : verifica

Prestamo "1" --> "1..2" DocumentoContrato
Prestamo "1" --> "1..*" Desembolso
Desembolso "1" --> "1" CuentaBancaria : destino

Prestamo "1" --> "1..*" Cuota
Cuota "1" --> "0..*" Pago

Prestamo "1" --> "0..*" AvisoCobranza
AvisoCobranza "0..*" --> "0..1" Cuota : refiereA

Tarifa "0..*" --> "0..*" Simulacion : usadaEn
Tarifa "0..*" --> "0..*" Prestamo : aplicadaEn

note for Solicitud "estado ∈ {ingresada, rechazada, aprobada}"
note for DocumentoSolicitud "estadoOCR ∈ {pendiente, extraido, fallido}"
note for EvaluacionRiesgo "decision ∈ {aprueba, rechaza, condicional}"
note for Prestamo "estado ∈ {activo, pagado, moroso, vencido}"
note for Cuota "estado ∈ {pendiente, pagada, atrasada}"
note for Pago "medio ∈ {WEBPAY, SERVIPAG, TRANSFERENCIA}"
```