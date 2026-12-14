# Homelab

Servidor propio armado con una notebook vieja, para practicar administración de sistemas, redes y seguridad **fuera de producción**. La idea: todo lo que después aplico en el [servidor de producción](https://github.com/rami-fresia/production-vps-infrastructure) lo pruebo primero acá, donde equivocarse no le corta el servicio a nadie.

> **Estado:** en construcción. El servidor ya corre Linux y lo uso todos los días por SSH. Los servicios del roadmap se van documentando a medida que los monto.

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
| Sistema | Linux, solo como servidor (sin Windows) |

**Por qué una notebook vieja y no un VPS en la nube:** intenté con el plan gratuito de Oracle Cloud y lo rechazaron por el tipo de tarjeta, y un VPS pago me sobraba para practicar. Una máquina propia es gratis y, además, obliga a resolver cosas que un proveedor de nube te da resueltas: energía, red, acceso remoto y hardware limitado.

## Reglas del laboratorio

1. **No se toca la red de la casa.** Ni el router, ni el Wi-Fi, ni los dispositivos de la familia. Todo lo que hago queda dentro del servidor y de mis propios equipos. Nada de abrir puertos ni de cambiar la configuración del router.
2. **Primero acá, después en producción.** Hardening, backups y monitoreo se prueban en el homelab antes de tocar el servidor real.
3. **Todo se documenta.** Cada servicio que monto queda explicado en este repo.

## Cómo lo uso

```mermaid
flowchart LR
    PC["PC / notebook / celular<br/>(Termius)"] -->|"SSH · red local"| HL["Homelab<br/>Linux"]
    HL --> CC["Claude Code<br/>desarrollo"]
    HL --> PR["Proyectos personales"]
    HL -.->|"próximo: monitoreo externo"| VPS["VPS de producción"]
```

- **Acceso por SSH** desde Termius, en la red local.
- **Entorno de desarrollo:** trabajo mis proyectos personales directamente en el servidor con Claude Code (por ejemplo, un dashboard de finanzas personales).
- **Separado del trabajo:** antes usaba el servidor de producción para proyectos propios; los saqué de ahí y ahora todo lo personal vive acá.

## Roadmap

| # | Proyecto | Para qué | Estado |
|---|----------|----------|--------|
| 1 | Servidor Linux con acceso por SSH | Base de todo lo demás | ✅ Funcionando |
| 2 | **NOC con Uptime Kuma** | Monitorear **desde afuera** el VPS de producción: que n8n y Supabase respondan por HTTPS, que el puerto SSH esté vivo y que los certificados no estén por vencer, con alertas. Hoy el VPS solo tiene monitoreo interno (Netdata), que no avisa si se cae el servidor entero | ⏳ Próximo |
| 3 | Hardening de SSH | Practicar usuario con `sudo`, acceso solo por clave, `PermitRootLogin no` y fail2ban antes de aplicarlo en producción | Pendiente |
| 4 | Zabbix | Monitoreo con métricas e historial, como en un NOC real | Pendiente |
| 5 | Acceso remoto con Tailscale | Llegar al homelab desde afuera de casa **sin abrir puertos en el router** (respeta la regla 1) | Pendiente |
| 6 | Backups del homelab | Respaldo de los proyectos que viven acá | Pendiente |

Monitorear producción desde el homelab cumple la regla 1: Uptime Kuma solo hace **consultas salientes** hacia el VPS, así que no hay que abrir nada en la red de la casa.

## Documentación

Cada servicio se va a documentar en dos versiones:
- **Técnica:** comandos, configuración y decisiones.
- **Simple:** qué es, para qué sirve y cómo se usa, para releerla y entenderla rápido.
