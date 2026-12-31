[English](README.md) &nbsp; / &nbsp; **Español**

<h1 align="center">Puertos de acceso y límites entre VLAN</h1>

Compara la función prevista de cada puerto con su modo operativo. Distingue los puertos de usuario de los troncales autorizados y revisa sus VLAN permitidas.

Revisé las capturas que ya acompañaban a este laboratorio. Las observaciones corresponden al material original. La revisión del 27 de diciembre de 2026 no incluyó tráfico en vivo.

## 1. Comparar la función prevista con la configuración

En `Gi0/1` identifiqué `switchport mode access`, la VLAN 10 y `switchport nonegotiate`. El aviso de PortFast distingue el caso de un enlace troncal. Para completar la ficha faltan la consulta del modo operativo y una comprobación de tráfico autorizado.

![Comparar la función prevista con la configuración](images/dtp_05_mitigacion_puerto_acceso.png)

## Registro de verificación

Para una nueva medición, guarda una copia privada de la hoja. Usa el mismo equipo, la misma VLAN y el mismo intervalo. Incluye la fuente y la fecha de cada observación y deja sin rellenar lo que no hayas comprobado.

| Observación | Estado inicial | Después del control | Evidencia, origen y fecha |
| --- | --- | --- |
| Función prevista | | | |
| Modo operativo | | | |
| VLAN asignada | | | |
| Tráfico autorizado | | | |

Un equipo con servicio de voz y datos puede tener dos VLAN documentadas. Revisa el servicio previsto antes de considerarlo una discrepancia.

[Descargar la hoja CSV](docs/observaciones.csv) · [Cisco](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/lyr2-fwd/vlan/vlan-configuration-guide/configure-vlan-trunks.pdf#page=19)

---

[MIT](LICENSE) · [Traducción](docs/LICENSE.es.md) para las aportaciones originales de Michael Robles. Las dependencias, marcas y obras de terceros conservan sus propias condiciones.
