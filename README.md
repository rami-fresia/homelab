# Homelab

Servidor propio armado con una notebook vieja, para practicar administración de sistemas, redes y seguridad **fuera de producción**. La idea: todo lo que después aplico en el [servidor de producción](https://github.com/rami-fresia/production-vps-infrastructure) lo pruebo primero acá, donde equivocarse no le corta el servicio a nadie.

> **Estado:** en construcción. Ya corre Ubuntu Server con Docker y Tailscale, y lo uso todos los días por SSH. Los servicios del roadmap se van documentando a medida que los monto.

---

## Hardware

| Componente | Detalle |
|------------|---------|
| Equipo | Notebook Samsung reciclada |
| CPU | 2 núcleos / 2 hilos, 1,8 GHz |
| RAM | 8 GB DDR3 SODIMM |
| Disco | HDD 500 GB |
| Red | Wi-Fi (no tiene puerto Ethernet) |
| Energía | Batería agotada: funciona siempre enchufada |
| Sistema | Ubuntu Server (sin entorno gráfico ni Windows) |
| Contenedores | Docker |
| Acceso remoto | Tailscale (VPN mesh, sin abrir puertos) |

**Por qué una notebook vieja y no un VPS en la nube:** intenté con el plan gratuito de Oracle Cloud y lo rechazaron por el tipo de tarjeta, y un VPS pago me sobraba para practicar. Una máquina propia es gratis y, además, obliga a resolver cosas que un proveedor de nube te da resueltas: energía, red, acceso remoto y hardware limitado.

## Reglas del laboratorio

1. **No se toca la red de la casa.** Ni el router, ni el Wi-Fi, ni los dispositivos de la familia. Todo lo que hago queda dentro del servidor y de mis propios equipos. Nada de abrir puertos ni de cambiar la configuración del router.
2. **Primero acá, después en producción.** Hardening, backups y monitoreo se prueban en el homelab antes de tocar el servidor real.
3. **Todo se documenta.** Cada servicio que monto queda explicado en este repo.

## Cómo lo uso

```mermaid
flowchart LR
    PC["Mis dispositivos<br/>(Termius)"] -->|"SSH por Tailscale<br/>(sin abrir puertos)"| HL["Homelab<br/>Ubuntu Server"]
    HL --> CC["Claude Code<br/>desarrollo"]
    HL --> DK["Docker<br/>servicios"]
    HL -.->|"próximo: monitoreo externo"| VPS["VPS de producción"]
```

- **Acceso por SSH a través de Tailscale.** Tailscale arma una red privada cifrada (WireGuard) entre mis dispositivos, así llego al servidor desde cualquier lado **sin abrir ni un puerto en el router de casa**. Cumple la regla 1 sin resignar acceso remoto.
- **Servicios en Docker:** cada servicio que pruebo corre en su propio contenedor, igual que en producción. Se levanta, se rompe y se borra sin ensuciar el sistema.
- **Entorno de desarrollo:** trabajo mis proyectos personales directamente en el servidor con Claude Code (por ejemplo, un dashboard de finanzas personales).
- **Separado del trabajo:** antes usaba el servidor de producción para proyectos propios; los saqué de ahí y ahora todo lo personal vive acá.

## Roadmap

| # | Proyecto | Para qué | Estado |
|---|----------|----------|--------|
| 1 | Ubuntu Server + SSH | Base de todo lo demás | ✅ Funcionando |
| 2 | Docker | Correr servicios aislados, igual que en producción | ✅ Funcionando |
| 3 | Acceso remoto con Tailscale | Llegar al homelab desde afuera de casa sin abrir puertos en el router | ✅ Funcionando |
| 4 | **NOC con Uptime Kuma** | Monitorear **desde afuera** el VPS de producción: que n8n y Supabase respondan por HTTPS, que el puerto SSH esté vivo y que los certificados no estén por vencer, con alertas. Hoy el VPS solo tiene monitoreo interno (Netdata), que no avisa si se cae el servidor entero | ⏳ Próximo |
| 5 | Hardening de SSH | Practicar usuario con `sudo`, acceso solo por clave, `PermitRootLogin no` y fail2ban antes de aplicarlo en producción | Pendiente |
| 6 | Zabbix | Monitoreo con métricas e historial, como en un NOC real | Pendiente |
| 7 | DNS propio | Resolver nombres y filtrar publicidad **solo para mis dispositivos**, a través de Tailscale, sin tocar el DNS del router (respeta la regla 1) | Pendiente |
| 8 | Backups del homelab | Respaldo de los proyectos que viven acá | Pendiente |

Monitorear producción desde el homelab cumple la regla 1: Uptime Kuma solo hace **consultas salientes** hacia el VPS, así que no hay que abrir nada en la red de la casa.

## Documentación

Cada servicio se va a documentar en dos versiones:
- **Técnica:** comandos, configuración y decisiones.
- **Simple:** qué es, para qué sirve y cómo se usa, para releerla y entenderla rápido.
