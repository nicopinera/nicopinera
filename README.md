<img align="right" src="https://user-images.githubusercontent.com/5713670/87202985-820dcb80-c2b6-11ea-9f56-7ec461c497c3.gif" alt="Gato de GitHub animado" width="230">

# Nico Piñera

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nicolas-pi%C3%B1era-07860727b/)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:nicolaspinera@gmail.com)
[![Stack-dos](https://img.shields.io/badge/Stack--dos-24292f?style=for-the-badge&logo=github&logoColor=white)](https://stack-dos.github.io/porfolio_stack-dos/)

```yaml
rol: Infraestructura · DevOps/SRE · Backend
ubicación: Córdoba, Argentina
estudios: Ingeniería en Computación, UNC (95 %)
trabajo: Data center de la UNC
infra: [Linux, Proxmox, Docker, Ansible, Grafana]
desarrollo: [Python, TypeScript, Next.js, Supabase]
ia: [Claude Code, GitHub Copilot]
```

Trabajo en el data center de la universidad con servidores físicos, clusters Proxmox y herramientas propias de monitoreo en Python. También desarrollo aplicaciones web con Next.js, Supabase y Vercel.

Busco crecer en infraestructura, DevOps/SRE o desarrollo backend.

## Experiencia

**Practicante de Infraestructura y Automatización** · Prosecretaría de Informática, UNC · *dic 2025 – actualidad*

- Puesta en marcha de servidores Dell, HP y Lenovo, creación de clusters Proxmox VE y migración de máquinas virtuales desde VMware.
- Desarrollo y despliegue de las herramientas internas de monitoreo e inventario que se detallan abajo.

**Desarrollador freelance** · Sistema de gestión para un sanatorio, en equipo · *nov 2026 – actualidad*

- Órdenes de pago, retenciones y autorizaciones, con permisos a nivel de fila y columna en PostgreSQL.

## Proyectos

### Herramientas para el data center

Están en producción en la UNC, así que los repositorios son privados.

**Monitoreo de UPS y PDU.** Dos servicios que consultan por SNMP 27 UPS y 14 PDU: baterías, carga, temperatura y humedad. Publican las métricas en Grafana y avisan en Google Chat cuando una alerta aparece o se resuelve. En los PDU, las alertas usan histéresis para no repetirse cuando un valor oscila cerca del límite.

`Python` `SNMP` `Docker` `Telegraf` `InfluxDB` `Grafana` `SQLite`

**Inventario de discos.** App web con API en Flask y frontend en React. Cada 6 horas se sincroniza con las placas de gestión de los servidores y guarda el historial de cada disco. El acceso a los servidores de storage se configura con Ansible.

`Python` `Flask` `React` `TypeScript` `Redfish` `SNMP` `Ansible` `Apache`

**Cómo se despliegan.** Un merge a `main` llega solo a producción:

1. GitLab CI corre linters, tipos, tests con cobertura mínima (85 % a 99 %, según el proyecto) y auditoría de dependencias.
2. La VM detecta el commit nuevo y lo despliega. UPS y PDU prueban la imagen Docker antes de activarla; el inventario hace un backup de la base.
3. Si algo falla, queda en uso la versión anterior.

### Aplicaciones web con Supabase y Vercel

**[Asistencia para coaches](https://github.com/nicopinera/asistencia-coach-basquet)** · [Ver demo](https://asistencia-coach-basquet.vercel.app). Reemplaza las planillas de Excel con las que tomaba asistencia como entrenador de básquet.

- Cada entrenador ve solo sus datos, con Row Level Security en PostgreSQL y Supabase Auth.
- GitHub Actions prueba la base con pgTAP y después aplica las migraciones en producción.
- Un backup semanal de la base se guarda cifrado.

**Gestión de ventas para un comercio de repuestos** · *Repositorio privado*. Ventas, gastos, proveedores y deudas, con tests end-to-end en Playwright.

`Next.js` `TypeScript` `PostgreSQL` `Supabase` `Vercel` `GitHub Actions`

### Más proyectos

| Proyecto | Qué es | Stack |
| --- | --- | --- |
| [**StatsPro**](https://github.com/Stack-dos/app_estadisticas) | App de escritorio offline para que entrenadores de básquet carguen partidos y obtengan estadísticas avanzadas. Hecha en equipo en Stack-dos, con [instaladores para Windows y Linux](https://github.com/Stack-dos/app_estadisticas/releases). | Python, Flet, SQLite |
| [**Procesador RISC-V**](https://github.com/nicopinera/tps-arqui) | Pipeline RV32I de 5 etapas a 85 MHz sobre FPGA, con forwarding y manejo de riesgos. Se programa y depura por UART desde una app propia, con ensamblador y simulador. El CI compara el hardware contra un modelo de referencia. Hecho en equipo. | Verilog, Python, Basys 3 |
| [**Herramientas de sistema para Linux**](https://github.com/nicopinera/modulo_monitoreo_linux) | Métricas de `/proc` exportadas a Prometheus, una shell con IPC y un asignador de memoria propio. | C, CMake, Prometheus |
| [**Capa física de LoRa**](https://github.com/nicopinera/com-dig) | Modulación y demodulación LoRa a partir de papers, validada con curvas de error y probada con SDR. | Python, NumPy |
| [**Generador y adquisidor de señales**](https://github.com/nicopinera/tpfinal_digital3) | Firmware que genera señales por DAC con DMA y muestrea por ADC, con gráfico y FFT en la PC. | C, LPC1769, Python |

## Desarrollo con IA

Uso **Claude Code** y **GitHub Copilot** en mi trabajo diario. Parto de un documento de requisitos y decisiones de diseño escritas, y verifico el resultado con tests, tipos y CI.

## Stack

| | |
| --- | --- |
| **Infraestructura** | <img src="https://skillicons.dev/icons?i=linux,docker,kubernetes,ansible,grafana,prometheus,bash" alt="Linux, Docker, Kubernetes, Ansible, Grafana, Prometheus, Bash" height="40"> |
| **Backend y web** | <img src="https://skillicons.dev/icons?i=py,go,flask,postgres,sqlite,supabase,ts,react,nextjs" alt="Python, Go, Flask, PostgreSQL, SQLite, Supabase, TypeScript, React, Next.js" height="40"> |
| **Sistemas y embebidos** | <img src="https://skillicons.dev/icons?i=c,cpp,cmake" alt="C, C++, CMake" height="40"> |
| **CI/CD** | <img src="https://skillicons.dev/icons?i=git,githubactions,gitlab,vercel" alt="Git, GitHub Actions, GitLab, Vercel" height="40"> |

También uso Proxmox VE, VMware, SNMP, Redfish, Telegraf, InfluxDB, Zabbix, Verilog y Assembly.

## Actividad

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nicopinera/nicopinera/output/stats-dark.svg">
  <img src="https://raw.githubusercontent.com/nicopinera/nicopinera/output/stats.svg" alt="Estadísticas de GitHub" height="165">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nicopinera/nicopinera/output/langs-dark.svg">
  <img src="https://raw.githubusercontent.com/nicopinera/nicopinera/output/langs.svg" alt="Lenguajes más usados" height="165">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=nicopinera&locale=es&hide_border=true&theme=github-dark-blue">
  <img src="https://streak-stats.demolab.com?user=nicopinera&locale=es&hide_border=true" alt="Racha de contribuciones">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nicopinera/nicopinera/output/snake-dark.svg">
  <img src="https://raw.githubusercontent.com/nicopinera/nicopinera/output/snake.svg" alt="Viborita que recorre el gráfico de contribuciones">
</picture>

</div>

## Formación y otros

- **Ingeniería en Computación**, FCEFyN, UNC (2021 – actualidad)
- **Cursos de Cisco:** CCNA Introducción a las Redes y CyberOps
- **Entrenador de básquet**, Nivel 3 ENEBA (2020 – 2025). De ahí salieron StatsPro y la app de asistencia.
