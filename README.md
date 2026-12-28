<p align="center">
  <img src="TU_GIF.gif" alt="Lab Zabbix" width="100%"><img width="498" height="269" alt="banner gif" src="https://github.com/user-attachments/assets/6dd08fd9-79af-46d7-a3b7-31fc228a9cec" />
<img width="480" height="258" alt="banner gif" src="https://github.com/user-attachments/assets/5bd26d09-8496-4fc3-90b5-1d85d3510a2d" />


![Lab Zabbix](https://capsule-render.vercel.app/api?type=rect&color=0d1117&height=200&text=LAB%20ZABBIX&fontSize=70&fontColor=00f0ff)

# lab-zabbix
Lab de monitoreo con Zabbix 7.0: agente en Windows Server, alertas y gestión de incidentes

## Entorno
| Equipo | Rol |
|---|---|
| Ubuntu Server 22.04 | Servidor Zabbix (Apache + MariaDB) |
| Windows Server 2022 (DC01) | Host monitoreado con Zabbix Agent |

Virtualizado en VirtualBox con adaptador puente.

## Qué hice
1. Instalé Zabbix server y frontend.
2. Instalé el agente en Windows y abrí el puerto 10050.
3. Di de alta el host con el template "Windows by Zabbix agent".
4. Simulé incidentes y los investigué.

## Incidentes
| ID | Alerta | Diagnóstico | Resolución | Estado |
|---|---|---|---|---|
| INC-001 | Zabbix agent is not available | Servicio en Stopped | Start-Service | Resuelto (14 min) |

---------> Primer ataque a Zabbix con PowerShell 


<img width="536" height="316" alt="image" src="https://github.com/user-attachments/assets/93be8743-b4ab-48e8-8cfe-9c314d713e1e" />


---------> el rojo fue como salio y el verde fue como se soluciono (a un que el verde parpadea en rojo cuando esta mal en el sistema)


<img width="1766" height="849" alt="image" src="https://github.com/user-attachments/assets/c8b3079c-3d07-4e33-b7f5-3fcb01efe466" />


..........................................................................................................................................................................................................................................................
| ID | Alerta | Diagnóstico | Resolución | Estado |
|---|---|---|---|---|
| INC-002 | CPU queue length is too high | Carga generada con jobs de PowerShell | Stop-Job / Remove-Job | Pendiente |

---------> en esta imagen podemos ver una imagen donde apreciamos UN CPU Saturado



<img width="1869" height="708" alt="image" src="https://github.com/user-attachments/assets/455828df-24c5-48ee-9b52-07b10320519c" />


---------> DIAGNOSTICO EN POWERSHELL
<img width="753" height="157" alt="image" src="https://github.com/user-attachments/assets/610287dd-84e1-4a10-b80c-a6599de29f79" />


---------> RESOLUCION


<img width="789" height="154" alt="image" src="https://github.com/user-attachments/assets/c1ac89bb-bacc-4fbc-a595-12d4bdc0a256" />

..........................................................................................................................................................................................................................................................




## Aprendizajes
- Host, item y trigger.
- Ciclo: detectar, reconocer, diagnosticar, resolver y documentar.
