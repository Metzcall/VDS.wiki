a.	Upgrade con muchos saltos:

+ Upgrade Path – Detalle de lo que rasque de las release notes [hgarciagil@fortinet.com](mailto:hgarciagil@fortinet.com) 
+ https://docs.fortinet.com/upgrade-tool

 

+ dia deb crashlog read (guardar)
+ dia deb crashlog clear
+ Dia deb con read en cada salto
+ Leer las líneas
+ dia sys ha checksum cluster – en cada salto
+ Limpiarlo cargando backup en el último salto (darle una pensada)


b.	Pruebas de Balanceo:

+ si hay problemas https://community.fortinet.com/t5/FortiGate/Technical-Tip-FortiGate-HA-Heartbeat-packet-Ethertypes/ta-p/197807 (Cisco)
+ Con sys ha: siempre poner group-id (por lo de las mac), no usar de hbdev puertos con port-monitor, sesion pickup en, tener port-monitor (por lo menos uno)
+ dia sys ha reset-uptime
+ https://community.fortinet.com/t5/FortiGate/Technical-Tip-How-to-force-HA-failover/ta-p/196696
+ Quitar puerto con port monitor
+ Dia sys ha chec cl

c.	Migración plataforma FAZ:
https://community.fortinet.com/t5/FortiAnalyzer/Technical-Tip-How-to-migrate-a-FortiAnalyzer-logs-and-config-to/ta-p/196888

[POR VERIFICAR POR GORKA]
Levantar un nuevo FAZ con licencias temporales (o trial)
Migrar la config
Apuntar los FortiGates al nuevo FAZ 
Fetch desde el antiguo
Quitar la conf del antiguo en los FortiGate

d.	FSSO con colector, problemas comunes:
	Una vez que importamos el evento del DC, el propio colector actualiza (por defecto cada 5 minutos) el estado de login del equipo. El firewall de Windows los deja en not-verified hasta que caduca 8h después (arreglado por GPO)
	Servicios/Software que se levantan con un usuario distinto del que está logueado en la máquina -> Nuevo evento de login -> override del login del usuario (arreglado ignorando usuarios de servicio, mandatory en todos los despliegues)
	RDP: Cuando ejecutan RDP varios usuarios en otra máquina se queda el último evento de login. Esto se soluciona, bien con el mismo agente que en entornos VDI (TSAgent), bien excluyendo SSO en estos equipos y poniendo el scheme a NTLM o algún otro método. (esto ya es más raro y los servidores suelen estar excluidos de FSSO, tampoco creo que sea muy generalizado)
	Doble interfaz: El problema suele estar relacionado con la resolución DNS interna, ya que los equipos con 2 IPs sólo reportan una al consultarlo, con lo que en el FortiGate todo lo que vaya por el otro interfaz estaría sin autenticar. Esto se soluciona bien con el mobility agent o bien https://community.fortinet.com/t5/FortiGate/Technical-Tip-FSSO-Dual-NIC/ta-p/190654. (Es raro que un equipo cambie de NIC y que no haya nuevo evento de login, si te levantas de cable a wifi, bloqueas el ordenador por el pasillo, pero bueno, también un clásico)

e.	Problemas HA https://community.fortinet.com/t5/FortiGate/Technical-Tip-Troubleshooting-a-checksum-mismatch-in-a-FortiGate/ta-p/197551 
Adjunto set de debug completo (31/01)