<div align="center">

<img src="./assets/banner.png" width="100%" alt="Enzo Mantovani, Founder y CEO de VANISUR"/>

<br/><br/>

[![vanisur.com](https://img.shields.io/badge/vanisur.com-141413?style=for-the-badge&logo=googlechrome&logoColor=D97757)](https://www.vanisur.com)
[![Email](https://img.shields.io/badge/vanisurdigital%40gmail.com-141413?style=for-the-badge&logo=gmail&logoColor=D97757)](mailto:vanisurdigital@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-141413?style=for-the-badge&logo=linkedin&logoColor=D97757)](https://www.linkedin.com/in/enzo-mantovani5/)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-141413?style=for-the-badge&logo=whatsapp&logoColor=D97757)](https://wa.me/5491178243027)

</div>

<br/>

## Quién soy

Fundé y dirijo **VANISUR**, una empresa de software de Buenos Aires que construye la infraestructura digital de negocios reales: comercios, gastronomía, concesionarias, inmobiliarias y aseguradoras.

Diseño el producto, escribo el código y lo pongo en producción. Hoy VANISUR tiene siete verticales funcionando, un panel central que controla las licencias de todos los clientes, y los primeros negocios en el aire.

## Qué es VANISUR

Un solo sistema, muchos negocios. Cada cliente recibe un sitio y un panel de gestión hechos para su rubro, y todos dependen de un cerebro central que emite y valida las licencias.

```
vanisur-admin (el cerebro)
│  clientes · membresías · licencias JWT · pagos · soporte
│
├── API pública de validación de licencias
├── SDK embebible que cargan todos los sitios
│
└── verticales (cada una con su sitio, su panel y su base aislada)
      comercio · kiosco · importados · gastronomía · concesionaria · inmobiliaria · seguros
```

| Vertical | Qué resuelve | Demo |
|---|---|---|
| Comercio | Catálogo, stock, pedidos por WhatsApp, panel de ventas | [tienda.demo.vanisur.com](https://tienda.demo.vanisur.com) |
| Gastronomía | Carta, pedidos, pantalla de cocina, caja | [gastro.demo.vanisur.com](https://gastro.demo.vanisur.com) |
| Concesionaria | Vidriera 0 km y usados, CRM de consultas | [concesionaria.demo.vanisur.com](https://concesionaria.demo.vanisur.com) |
| Inmobiliaria | Propiedades, consultas, seguimiento comercial | [inmobiliaria.demo.vanisur.com](https://inmobiliaria.demo.vanisur.com) |
| Seguros | Planes, cotizaciones, seguimiento de prospectos | [seguros.demo.vanisur.com](https://seguros.demo.vanisur.com) |
| Kiosco e importados | Variantes del motor de comercio | [kiosco](https://kiosco.demo.vanisur.com) · [importados](https://importados.demo.vanisur.com) |

**Decisiones de arquitectura que definen el producto**

- Un cerebro, muchos inquilinos: los clientes viven en una sola base de Supabase aislados por políticas de fila (RLS). El límite entre dos negocios es la política, no el código.
- Kill-switch de licencia: si una membresía se suspende en el cerebro, el sitio del cliente se bloquea solo. Ningún sitio funciona sin una licencia válida.
- Un motor compartido (`crm-core`) sincronizado a todas las verticales: un arreglo se hace una vez.
- Deploy manual y verificado, gate de tests de aislamiento antes de cada publicación, y post-mortems escritos cuando algo sale mal.

## Los dos productos nuevos

Se construyen desde septiembre de 2026. Los estados de abajo son medidos, no aspiracionales.

**VANISUR FLEX** · [vanisur.com/flex](https://www.vanisur.com/flex)
Pedidos, depósito y transporte en un solo sistema: gestión de pedidos (OMS), preparación y stock
por posición (WMS) y armado de rutas (TMS), conectados de punta a punta. Cada cuenta está aislada
en la base, y la API acepta pedidos con clave propia y tope por minuto. Next.js 15, TypeScript,
Prisma, PostgreSQL.

*Medido el 22/09/2026, corriendo acá:* **278 pruebas pasan** y **93 de 93 pasos del recorrido de
punta a punta**, hechos contra el servidor de verdad por HTTP, no contra maquetas. Una prueba de
carga del 14/09 metió **10.000 pedidos por la API a 30 por segundo** en una notebook, con 44 ms en
el percentil 95. Hay una demo para mostrar, sin clientes ni datos reales.

**Vanisur Platform** · [vanisur.com/platform](https://www.vanisur.com/platform)
Infraestructura para que un agente de IA opere una empresa sin romperla: identidad del negocio,
memoria, acciones con permisos, auditoría que sólo se agrega y corte de acceso al instante. El
agente habla por MCP y cada herramienta pasa por quién es, qué alcance tiene, en qué horario y con
qué tope; lo que no pasa queda registrado igual.

*Estado:* corre completa en una máquina, con pruebas, y hay una demostración publicada para
mirarla por dentro. **No está disponible para contratar**, y ninguna empresa cargada es real.

## Actividad

Los tres gráficos se generan desde el historial git real de todos mis repositorios, incluidos los privados, que es donde vive casi todo el código. No dependen de servicios de terceros.

<div align="center">

<img src="./assets/resumen.svg" width="100%" alt="Resumen de actividad"/>

<img src="./assets/ritmo.svg" width="100%" alt="Ritmo de trabajo: commits por mes, por hora del día y por día de la semana"/>

<img src="./assets/lenguajes.svg" width="100%" alt="Lenguajes por líneas de código"/>

</div>

## Stack

Lo que efectivamente corre en producción, no una lista de deseos.

![Next.js](https://img.shields.io/badge/Next.js_15-141413?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-141413?style=for-the-badge&logo=typescript&logoColor=3178C6)
![JavaScript](https://img.shields.io/badge/JavaScript-141413?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![Node.js](https://img.shields.io/badge/Node.js-141413?style=for-the-badge&logo=nodedotjs&logoColor=339933)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-141413?style=for-the-badge&logo=postgresql&logoColor=4169E1)
![Supabase](https://img.shields.io/badge/Supabase-141413?style=for-the-badge&logo=supabase&logoColor=3ECF8E)
![Prisma](https://img.shields.io/badge/Prisma-141413?style=for-the-badge&logo=prisma&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-141413?style=for-the-badge&logo=firebase&logoColor=FFCA28)
![Vercel](https://img.shields.io/badge/Vercel-141413?style=for-the-badge&logo=vercel&logoColor=white)
![Mercado Pago](https://img.shields.io/badge/Mercado_Pago-141413?style=for-the-badge&logo=mercadopago&logoColor=009EE3)
![Claude](https://img.shields.io/badge/Claude-141413?style=for-the-badge&logo=anthropic&logoColor=D97757)

## Cómo trabajo

- Producción primero: cada cambio se verifica en el dominio real, no en el repo.
- Seguridad como parte del producto: auditorías periódicas, credenciales fuera del código, 2FA obligatorio en el panel, RLS probado con una suite antes de cada deploy.
- Todo documentado: runbooks de alta, registro de riesgos, decisiones de arquitectura y memoria institucional que sobrevive a cualquier cambio de herramienta.
- IA como multiplicador, con criterio: la uso para construir más rápido, y la verificación sigue siendo mía.

<br/>

<details>
<summary><b>English</b></summary>
<br/>

I'm the founder and CEO of **VANISUR**, a software company in Buenos Aires that builds the digital infrastructure of real businesses: retail, restaurants, car dealerships, real estate and insurance agencies.

One system, many businesses. Every client gets a site and a management panel built for their industry, and all of them depend on a central brain that issues and validates licenses. Seven verticals are live, tenants are isolated with row-level security on a single Postgres database, and a license kill-switch blocks any site whose membership is suspended.

Two products built in September 2026, with measured states. **VANISUR FLEX** puts orders, warehouse and transport in one system: 278 tests and 93 of 93 end-to-end steps against the real server pass as of 22/09/2026, and a load run pushed 10,000 orders through the API at 30 per second on a laptop. **Vanisur Platform** is the identity, memory, permissioned-actions and audit layer for AI agents that operate a business: it runs on one machine with tests and a published walkthrough, and it is not available to buy.

The activity charts above are generated from the real git history of all my repositories, private ones included. Stack: Next.js, TypeScript, Node.js, PostgreSQL on Supabase, Prisma, Firebase, Vercel and Mercado Pago.

</details>

<br/>

<div align="center">
<sub>Buenos Aires, Argentina · <a href="https://www.vanisur.com">vanisur.com</a></sub>
</div>
