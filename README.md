# S.P.O.C.K.

**Sistema Para Organizar Cables Kaóticos**: gestión de switches y routers Juniper (Junos), switches Arista EOS y routers MikroTik (RouterOS) por SSH, para Windows (Globex).

- **Lee el equipo por SSH** y dibuja:
  - el frontal por miembro del Virtual Chassis / VCF (con su modelo y papel; también VCF mixtas QFX + EX) o por FPC;
  - VLANs, agregados (aeN), rutas estáticas, BGP con el estado de cada sesión;
  - ACLs: matriz de qué tráfico pasa de una VLAN a otra, filtros de firewall y listas de IPs;
  - en los MX (MX80, MX104…), subinterfaces, servidores PPPoE y NAT de la tarjeta multiservicios.
- **Topología**: une todos los equipos guardados por sus /30, LLDP, sesiones BGP y rutas estáticas, ordenados por su distancia a Internet (carrier → salida a Internet → lo que sale por ella). Con un asistente para **montar BGP entre dos equipos** (por ejemplo, de la VCF que habla con el carrier hacia el MX) que prepara los dos lados a la vez.
- **Cambia la configuración**:
  - puertos, VLANs, agregados y rutas;
  - grupos y vecinos BGP, y sus políticas;
  - ACLs en toda la VCF: permitir o denegar entre VLANs, IPs o listas de IPs de origen y destino, por protocolo y puerto;
  - subinterfaces y bridge-domains;
  - PPPoE (perfiles, VLANs automáticas, pools, RADIUS);
  - NAT (pools, reglas, service-sets).
- **Aplica de forma segura**. Primero enseña `show | compare` y hace `commit check`. Luego hace `commit confirmed` y lo confirma desde una segunda conexión SSH: si pierdes el acceso, Junos deshace el cambio solo.
- **Guarda versiones** de cada configuración leída: puedes compararlas, exportarlas y restaurarlas.
- **Historial atrás y adelante**: una línea de tiempo con «◀ Volver a la anterior» e «Ir a la siguiente ▶». En Juniper usa los rollback del propio equipo, con el mismo `commit confirmed` comprobado; en Arista y MikroTik usa las versiones guardadas.
- **Switches Arista EOS** (DCS-7050 y similares):
  - frontal con editor de puerto: descripción, encender o apagar, velocidad, acceso/troncal/ruteado y port-channel;
  - VLANs con IP e `ip routing` para enrutar entre ellas;
  - port-channels con LACP;
  - ACLs entre rangos de IP, VLANs y puertos;
  - IP de gestión.

  Los cambios se aplican con `configure session` y `commit timer`, se confirman desde otra conexión y se guardan con `write memory`.
- **Routers MikroTik** (RouterOS, sin wifi: RB4011, RB5009, CCR…):
  - frontal con los puertos dibujados igual que en Juniper y Arista, con editor de puerto: comentario, activar, VLANs e IPs, y **VLANs sobre una interfaz**;
  - direcciones IP en cualquier interfaz;
  - servidores PPPoE, perfiles PPP y **pools de IPs**;
  - **usuarios PPPoE**: alta, edición, baja, búsqueda, conectados y desconectar;
  - **firewall**: reglas de filter, nat y mangle (ver, activar, desactivar, borrar y crear);
  - rutas estáticas, nombre, DNS y copia de seguridad en el router.

  Los cambios se aplican en **modo seguro** y se confirman desde otra conexión: si pierdes el acceso, RouterOS los deshace solo.
- **Seguir VLAN** 🔍: busca una VLAN en todos los equipos (Juniper, Arista y MikroTik), los une por LLDP/MNDP y dibuja por dónde pasa. Eliges el equipo y el puerto de origen y de destino, y marca el camino de puerto a puerto, avisando si un extremo no lleva la VLAN o la lleva etiquetada. Los enlaces donde un lado lleva la VLAN y el otro no salen en rojo.
- **Usuarios PPPoE locales** del MX: alta, edición y baja, quién está conectado y desconectar abonados.
- **Histórico con autor y comentarios**: quién hizo cada cambio y qué se hizo (comentario editable, con quién y cuándo lo escribió).
- **Servidor** (`spock-servidor.exe`, opcional): lista común de equipos e histórico compartido, entrada con usuario del Directorio Activo o local, y permisos por equipo (ver, leer, cambiar, administrar) para usuarios y grupos. El servidor guarda las contraseñas de los equipos y hace las conexiones SSH, con auditoría.
- **RADIUS por MAC** 📡 (en el servidor): da de alta las MACs autorizadas con su VLAN y los PCs entran solos en la VLAN que les toca al enchufarse (MAB en Juniper, Arista y MikroTik). Incluye:
  - listas de MACs con su VLAN (cambiar la VLAN de la lista las mueve a todas) y acciones en bloque;
  - importar y exportar en CSV;
  - registro de autenticaciones y autorizar desde él;
  - switches con su secreto compartido;
  - VLAN opcional para las MACs desconocidas;
  - la configuración para pegar en cada switch.
- **Configuración**, **ayuda** integrada y **actualización automática firmada**.

Sin equipo a mano, «Abrir un ejemplo» abre el RADIUS por MAC con un simulador que hace de switch, o carga un EX4300, un QFX5100 VCF con BGP al carrier, un MX104, una VCF mixta, un Arista DCS-7050 o un MikroTik RB4011.

## Descarga

Descarga `spock.exe` de la [última versión](https://github.com/globexticservices/spock/releases/latest) y ábrelo. No necesita instalación.
Los datos se guardan en `%LOCALAPPDATA%\SPOCK`, y las contraseñas cifradas con DPAPI (solo para tu usuario de Windows).

Desde la 0.3.0 se actualiza solo: al arrancar comprueba si hay una versión nueva aquí, verifica su firma Ed25519 (`version.json`) y la instala; basta con reiniciar. Si vienes de la 0.2.0, descarga la 0.3.0 a mano una vez.

### Servidor

En un Windows unido al dominio, como administrador, con `spock-servidor.exe` de la misma Release:

```
spock-servidor instalar
spock-servidor admin admin "contraseña-larga"
spock-servidor permiso "DOMINIO\Redes" administrar
```

Queda como servicio «SpockServidor» en el puerto 8444 (HTTPS con certificado propio; `spock-servidor huella` enseña su huella para comprobarla al conectar). En cada PC: «🖧 Servidor…».

Para el **RADIUS por MAC**, entra como administrador y abre «📡 RADIUS»:

1. En «Switches», da de alta los switches con su secreto.
2. En «MACs autorizadas», da de alta las MACs.
3. En «Ajustes», enciéndelo. Escucha en UDP 1812 y 1813, y el servicio abre esos puertos en el cortafuegos.
4. «Configurar un switch» te da lo que hay que pegar en cada equipo.

Este repositorio solo contiene las descargas; el código fuente es interno.
