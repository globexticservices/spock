# S.P.O.C.K.

**Sistema Para Organizar Cables Kaóticos**: gestión de switches y routers Juniper (Junos) por SSH, para Windows (Globex).

- **Lee el equipo por SSH** y dibuja:
  - el frontal por miembro del Virtual Chassis o por FPC;
  - VLANs, agregados (aeN), rutas estáticas, BGP con el estado de cada sesión;
  - en los MX (MX80, MX104…), subinterfaces, servidores PPPoE y NAT de la tarjeta multiservicios.
- **Topología**: une todos los equipos guardados por sus /30, LLDP, sesiones BGP y rutas estáticas. Pensada, por ejemplo, para dos QFX5100 en Virtual Chassis Fabric con BGP o estáticas hacia un MX.
- **Cambia la configuración**:
  - puertos, VLANs, agregados y rutas;
  - grupos y vecinos BGP, y sus políticas;
  - subinterfaces y bridge-domains;
  - PPPoE (perfiles, VLANs automáticas, pools, RADIUS);
  - NAT (pools, reglas, service-sets).
- **Aplica de forma segura**. Primero enseña `show | compare` y hace `commit check`. Luego hace `commit confirmed` y lo confirma desde una segunda conexión SSH: si pierdes el acceso, Junos deshace el cambio solo.
- **Guarda versiones** de cada configuración leída: puedes compararlas, exportarlas y restaurarlas.

Sin equipo a mano, «Abrir un ejemplo» carga un EX4300, un QFX5100 VCF o un MX104 de borde.

## Descarga

Descarga `spock.exe` de la [última versión](https://github.com/globexticservices/spock/releases/latest) y ábrelo. No necesita instalación.
Los datos se guardan en `%LOCALAPPDATA%\SPOCK`, y las contraseñas cifradas con DPAPI (solo para tu usuario de Windows).

Este repositorio solo contiene las descargas; el código fuente es interno.
