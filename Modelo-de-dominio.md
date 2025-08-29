# Modelo de dominio

```mermaid

classDiagram
class Cliente {
  +rut
  +nombre
  +email
  +celular
}
class Simulacion {
  +monto
  +plazoMeses
  +tasa
  +fecha
}
class Solicitud {
  +fecha
  +montoSolicitado
  +canal
  +estado
}
class Documento {
  +tipo
  +uri
  +hash
  +fechaCarga
}
class EvaluacionRiesgo {
  +puntaje
  +decision
  +fecha
  +motivos
}
class ReglaAdmisibilidad {
  +codigo
  +descripcion
  +vigente
}
class Prestamo {
  +id
  +monto
  +tasaAnual
  +plazoMeses
  +fechaActivacion
}
class Contrato {
  +numero
  +fechaEmision
  +uriPDF
}
class Firma {
  +proveedor
  +metodo
  +timestamp
}
class EvidenciaFirma {
  +hash
  +certificado
  +uri
}
class Desembolso {
  +fecha
  +monto
  +confirmacion
}
class CuentaBancaria {
  +banco
  +tipo
  +numero
  +titular
}
class Cuota {
  +nro
  +vencimiento
  +capital
  +interes
  +estado
}
class Pago {
  +fecha
  +monto
  +codigoTx
  +autorizador
}
class MedioPago {
  +proveedor
  +canal
}
class AvisoCobranza {
  +tipo
  +fechaEnvio
}
class Campaña {
  +nombre
  +fecha
  +montoPreAprobado
}
class Tarifa {
  +tipo
  +valor
  +vigenciaDesde
  +vigenciaHasta
}

Cliente "1" --> "0..*" Solicitud
Cliente "1" --> "0..*" Prestamo
Simulacion "1" --> "0..1" Solicitud : baseDe
Solicitud "1" --> "0..*" Documento
Solicitud "1" --> "1" EvaluacionRiesgo
EvaluacionRiesgo "1" --> "0..*" ReglaAdmisibilidad : verifica
Solicitud "0..1" --> "1" Prestamo : aprueba
Prestamo "1" --> "1" Contrato
Contrato "1" --> "1" Firma
Firma "1" --> "1" EvidenciaFirma
Prestamo "1" --> "1" Desembolso
Desembolso "1" --> "1" CuentaBancaria
Prestamo "1" --> "1..*" Cuota
Cuota "1" --> "0..*" Pago
Pago "1" --> "1" MedioPago
Prestamo "1" --> "0..*" AvisoCobranza
Campaña "0..1" --> "0..*" Solicitud : origina
Tarifa "0..*" --> "0..*" Prestamo : aplicaA
```