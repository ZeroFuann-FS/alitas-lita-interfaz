# Alitas Lita · Página de pedidos y panel

Página web de pedidos y panel de administración para **Alitas Lita**, un negocio de alitas y boneless en Misantla, Veracruz, que vende a domicilio por Instagram y WhatsApp. El cliente arma su orden en la página y el pedido le llega a la dueña por WhatsApp ya escrito. Desde el panel, ella maneja el menú, los precios, las promos, los pedidos, los gastos y sus números del mes, sin depender de nadie.

Lo hice de punta a punta: diseño, programación, base de datos, seguridad, publicación y los manuales para la dueña. **Está en uso:** [alitas-lita.pages.dev](https://alitas-lita.pages.dev)

![Portada de la página de Alitas Lita](capturas/pagina-portada.jpg)

> Este repositorio es una vitrina del proyecto y se publica con permiso del negocio. El código fuente está en un repositorio privado.

## El problema

Los pedidos llegaban por mensaje y se iban armando a mano: preguntar qué sabores hay, cuánto cuesta, cuántos antojitos, a qué dirección. Las ventas y los gastos se anotaban en un Excel aparte. El negocio necesitaba algo donde el cliente pidiera solo, sin perder el trato por WhatsApp, y donde la dueña pudiera cambiar el menú y ver cómo le va sin saber de programación.

## Lo que hice

- **Diseño propio con la identidad de la marca.** Colores de su presentación (naranja `#FF7A00`, negro y madera clara), el logo de la marca y fotos reales de sus platillos. Pasó por varias versiones con la dueña hasta que quedó a su gusto.
- **Arma tu orden.** Eliges alitas o boneless, tamaño y hasta 2 sabores. El plato cambia en vivo según la salsa y, si eliges dos, se ve mitad y mitad.
- **Un solo ticket para todo.** Alitas, boneless y antojitos van en el mismo pedido. Los antojitos se piden «con todo» o sin algún ingrediente.
- **Pedido por WhatsApp.** El mensaje se escribe solo con formato y trae un enlace al ticket del pedido. Funciona distinto en iPhone, Android y computadora para que siempre abra bien.
- **Abierto o cerrado según su horario real**, con la zona horaria de Misantla. La dueña lo puede cambiar a mano y al otro día vuelve solo al horario.
- **Promos que se cobran solas.** Precio especial, descuento, 2×1, combo o envío gratis desde cierto monto, con días y fechas. Se crean desde el panel como una frase («Boneless grande a $159») y el ticket aplica el descuento sin códigos.
- **Panel de la dueña.** Pedidos del día en vivo, ventas a mano (llamada, Instagram, en el local), menú y precios, sabores con su nivel de picor, productos agotados que vuelven solos al otro día, eventos, gastos e historial.
- **Historial con ganancia.** Ventas entregadas menos gastos por mes, año o fechas, comparación con el periodo anterior, lo más vendido, sabores favoritos y descarga a Excel.
- **Funciona en celular y en laptop**, tanto la página como el panel.
- **Manuales para la dueña** en PDF, versión celular y versión laptop, con capturas paso a paso.

## Página

### Laptop

| Promos | Arma tu orden |
|---|---|
| ![Cupones de promos](capturas/pagina-promos.jpg) | ![Armado de la orden con el ticket a un lado](capturas/pagina-orden.jpg) |
| **Antojitos** | **Terminar el pedido** |
| ![Lista de antojitos](capturas/pagina-antojitos.jpg) | ![Datos del cliente y envío por WhatsApp](capturas/pagina-pedido.jpg) |

![Pie de la página con el WhatsApp del negocio](capturas/pagina-pie.jpg)

### Celular

| Portada | Sabores | Ticket | Antojitos | Pedido |
|---|---|---|---|---|
| ![Portada en celular](capturas/cel-portada.jpg) | ![Elegir dos sabores](capturas/cel-sabores.jpg) | ![Ticket del pedido](capturas/cel-ticket.jpg) | ![Antojitos en celular](capturas/cel-antojitos.jpg) | ![Terminar el pedido](capturas/cel-pedido.jpg) |

## Panel de administración

| Inicio de sesión | Inicio |
|---|---|
| ![Inicio de sesión del panel](capturas/panel-login.jpg) | ![Inicio con letrero de abierto y pendientes](capturas/panel-inicio.jpg) |
| **Pedidos de hoy** | **Menú** |
| ![Pedidos del día para marcar como entregados](capturas/panel-pedidos.jpg) | ![Menú con precios editables](capturas/panel-menu.jpg) |
| **Sabores** | **Promos** |
| ![Sabores con nivel de picor](capturas/panel-sabores.jpg) | ![Promos como cupones](capturas/panel-promos.jpg) |
| **Gastos** | **Historial** |
| ![Gastos del mes](capturas/panel-gastos.jpg) | ![Historial con ganancia y gráfica](capturas/panel-historial.jpg) |

El panel en celular:

| Inicio | Pedidos | Historial |
|---|---|---|
| ![Panel en celular: inicio](capturas/cel-panel-inicio.jpg) | ![Panel en celular: pedidos](capturas/cel-panel-pedidos.jpg) | ![Panel en celular: historial](capturas/cel-panel-historial.jpg) |

## Cómo está armado

```mermaid
flowchart LR
    C[Cliente] --> P["Página de pedidos<br/>React + TypeScript"]
    P -- "pedido" --> DB[("Supabase<br/>Postgres + RLS")]
    P -- "mensaje con enlace al ticket" --> W[WhatsApp del negocio]
    D[Dueña] --> A["Panel /admin"]
    A -- "login" --> AU[Supabase Auth]
    A -- "menú, promos, gastos" --> DB
    DB -- "pedidos en vivo" --> A
    A -- "fotos" --> S[Supabase Storage]
```

**Tecnologías:** React 19, TypeScript estricto, Vite, Tailwind CSS 4, Supabase (Postgres, Auth, Storage y Realtime) y Cloudflare Pages. Diseño propio, sin librerías de componentes. El Excel se genera en el navegador sin librerías.

## Seguridad y datos

- Reglas de acceso en la base de datos (RLS): cualquiera puede ver el menú, pero solo la dueña puede editarlo, ver pedidos o subir fotos.
- Los totales del pedido se validan en el servidor, no se confía en lo que manda el navegador.
- Límite de pedidos por persona y en general para evitar abusos.
- El cliente tiene 5 minutos para corregir su pedido. Los enlaces de los tickets caducan y los datos personales se anonimizan a los 90 días.
- Aviso de privacidad y términos conforme a la ley mexicana, y encabezados de seguridad (CSP y HSTS).

## Pendiente

- Dominio propio.
- Foto del sabor piña habanero.
- Promos reales cuando el negocio las lance (hoy están cargadas, pero apagadas).

## Autor

- **Jose Juan Juarez Martinez**: diseño, desarrollo y publicación · [Portafolio](https://zerofuann.vercel.app) · [LinkedIn](https://www.linkedin.com/in/josejuanjuarezmartinez)

Las capturas usan pedidos, clientes, gastos y promos de ejemplo. La marca, el logo y las fotos son de Alitas Lita y se muestran con su permiso.

© 2026 Jose Juan Juarez Martinez. Todos los derechos reservados.
