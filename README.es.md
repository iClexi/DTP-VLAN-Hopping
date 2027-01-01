[English](README.md) &nbsp; / &nbsp; **Español**

# DTP y VLAN Hopping · Puertos de acceso y enlaces troncales

La consulta inicial de SW1 regresó directamente al indicador de la consola. En la segunda, `Gi0/1` figuraba como `trunking`. La práctica muestra cómo leer ese cambio y cómo quedó configurado cada tipo de enlace.

> Práctica en una red virtual aislada. Las capturas y los resultados pertenecen al laboratorio original. Los identificadores se han omitido en los ejemplos que los contenían.

## 1. Topología utilizada

```text
         R-1 (Fa0/0)
              |
            Gi0/0
             SW1
            /   \
    Gi0/1  /     \  Gi0/2
       VLAN 10   VLAN 20
```

| Equipo | Rol | Interfaz | Red o VLAN |
| --- | --- | --- | --- |
| R-1 | Puerta de enlace | Fa0/0 | Red de la maqueta, /24 |
| SW1 | Conmutador | Gi0/0, Gi0/1, Gi0/2 | VLAN 10 y VLAN 20 |
| Kali Linux VMware | Estación de prueba | eth0 hacia Gi0/1 | VLAN 10 |
| Kali-1 | Segundo equipo de la práctica | SW1 Gi0/2 | VLAN 20 |

El diseño reserva Gi0/0 para el enlace troncal de confianza y asigna Gi0/1 a una estación. Por eso el puerto que aparece en la consulta importa tanto como la lista de VLAN.

## 2. Estado inicial de SW1

En el conmutador se consultaron los enlaces troncales activos.

```cisco
show interfaces trunk
```

![La consulta inicial vuelve al indicador de SW1 sin listar puertos](images/dtp_02_trunk_antes_ataque.png)

La primera captura no muestra ninguna interfaz en la lista. Para conocer el modo administrativo y la VLAN asignada a un puerto de acceso se necesita además la configuración de ese puerto.

## 3. Verificación del cambio de estado

La segunda captura recoge otra lectura de `show interfaces trunk` en SW1.

![Gi0/1 en estado trunking con encapsulación 802.1Q y las VLAN 10 y 20 permitidas](images/dtp_04_trunk_despues_ataque.png)

| Campo de la consola | Valor observado | Interpretación |
| --- | --- | --- |
| `Port` | `Gi0/1` | Interfaz que en el diseño corresponde al equipo de usuario. |
| `Mode` | `auto` | Modo administrativo mostrado por el equipo. |
| `Encapsulation` | `802.1q` | Encapsulación del enlace en esa lectura. |
| `Status` | `trunking` | Estado operativo del puerto. |
| `Native vlan` | `10` | VLAN nativa observada en Gi0/1 antes de la corrección. |

### VLAN permitidas, activas y en reenvío

La salida contiene tres listas distintas. Conviene leerlas en orden antes de sacar conclusiones sobre el tráfico.

| Apartado | Resultado para Gi0/1 |
| --- | --- |
| `Vlans allowed on trunk` | `10,20` |
| `Vlans allowed and active in management domain` | `10,20` |
| `Vlans in spanning tree forwarding state and not pruned` | `none` |

La última fila muestra `none`. La captura permite comprobar la negociación del troncal, pero no demuestra que los dos equipos intercambiaran tráfico entre VLAN.

## 4. Aplicar la contramedida en puertos de usuario

Los puertos de usuario no deben negociar trunks. La mitigación consiste en forzar modo acceso, asignar una VLAN específica y desactivar DTP con `switchport nonegotiate`.

```cisco
configure terminal
interface gi0/1
 description PUERTO-USUARIO-MITIGADO
 switchport mode access
 switchport access vlan 10
 switchport nonegotiate
 spanning-tree portfast
 no shutdown
end
write memory
```

![Gi0/1 en modo de acceso con VLAN 10, negociación desactivada y aviso de PortFast](images/dtp_05_mitigacion_puerto_acceso.png)

En `Gi0/1` identifiqué `switchport mode access`, la VLAN 10 y `switchport nonegotiate`. El aviso de PortFast distingue el caso de un enlace troncal. Para completar la ficha faltan la consulta del modo operativo y una comprobación de tráfico autorizado.

La advertencia de la consola indica que PortFast se destina al enlace de un equipo final. En el esquema, ese enlace es Gi0/1. El bloque siguiente corresponde a otro puerto.

## 5. Configurar troncales de confianza de forma explícita

Los enlaces que sí deben ser trunk se configuran manualmente y con DTP deshabilitado:

El bloque procede de los apuntes. La captura muestra los ajustes del troncal de Gi0/0 y termina antes de las últimas líneas de la transcripción.

```cisco
configure terminal
interface gi0/0
 description TRUNK-CONFIABLE
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 switchport nonegotiate
 no shutdown
end
write memory
```

![SW1 configura Gi0/0 como troncal estático y limita la lista a las VLAN 10 y 20](images/dtp_06_trunk_confiable.png)

Las dos configuraciones usan `switchport nonegotiate`. En Gi0/1 se combina con modo de acceso. En Gi0/0 se combina con modo troncal y una lista explícita de VLAN.

## 6. Usar una VLAN nativa sin usuarios

Para reducir riesgos de VLAN hopping, se recomienda usar una VLAN nativa no usada por usuarios:

```cisco
configure terminal
vlan 999
 name NATIVE_UNUSED
interface gi0/0
 switchport trunk native vlan 999
end
write memory
```

![Creación de NATIVE_UNUSED y asignación de la VLAN nativa 999 a Gi0/0](images/dtp_07_vlan_nativa_no_usada.png)

La VLAN 999 de este paso pertenece a Gi0/0. La primera lectura de la VLAN nativa 10 correspondía a Gi0/1. Son dos interfaces diferentes.

## 7. Resultado y comprobación final

| Interfaz | Uso previsto | Configuración registrada | Comprobación pendiente |
| --- | --- | --- | --- |
| Gi0/1 | Equipo final | Acceso, VLAN 10, sin negociación | Confirmar el modo operativo tras el cambio. |
| Gi0/0 | Troncal autorizado | 802.1Q, VLAN 10 y 20, nativa 999 | Cotejar el extremo remoto y el reenvío. |
| Gi0/2 | Segundo cliente | VLAN 20 en el esquema | Verificar el puerto y la conectividad permitida. |

Una lectura posterior de la misma consulta permite comparar el conjunto de troncales con la topología prevista. En la hoja se conserva aparte la prueba de tráfico autorizado.

## Registro de verificación

Para una nueva medición, guarda una copia privada de la hoja. Usa el mismo equipo, la misma VLAN y el mismo intervalo. Incluye la fuente y la fecha de cada observación y deja sin rellenar lo que no hayas comprobado.

| Observación | Estado inicial | Después del control | Evidencia, origen y fecha |
| --- | --- | --- | --- |
| Función prevista | | | |
| Modo operativo | | | |
| VLAN asignada | | | |
| Tráfico autorizado | | | |

Un equipo con servicio de voz y datos puede tener dos VLAN documentadas. Revisa el servicio previsto antes de considerarlo una discrepancia.

[Descargar la hoja CSV](docs/observaciones.csv) · [Cisco](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/lyr2-fwd/vlan/vlan-configuration-guide/configure-vlan-trunks.pdf#page=19)

---

[Licencia MIT](LICENSE) · [Traducción al español](docs/LICENSE.es.md)
