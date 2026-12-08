<img src="capturas/portada.jpg?v=2" alt="Página de Alitas Lita en laptop y celular, junto al panel de la dueña" width="100%">

# Alitas Lita

Página de pedidos y panel de administración para un negocio de alitas y boneless en Misantla, Veracruz.

[Ver la página en vivo](https://alitas-lita.pages.dev) · [Mi portafolio](https://zerofuann.vercel.app)

Alitas Lita vende por Instagram y WhatsApp, y cada pedido se armaba a mano por mensaje, preguntando qué sabores hay, cuánto cuesta, cuántos antojitos y a dónde se manda. Las ventas y los gastos se anotaban en un Excel aparte.

Lo que hice fue una página donde el cliente arma su pedido solo y luego se manda por WhatsApp ya escrito, así el negocio no pierde el trato directo con su gente. Además le hice un panel a Pao, la dueña, para que ella cambie el menú, los precios y las promos, y vea cuánto vendió y cuánto le quedó sin depender de nadie.

Hice el proyecto completo, desde el diseño con los colores y las fotos de la marca hasta la base de datos, la publicación y los manuales para Pao. Hoy ya está en uso.

> Este repositorio es una vitrina y se publica con permiso del negocio. El código está en un repositorio privado.

## Así pide el cliente

<table>
<tr>
<td width="25%"><img src="capturas/cel-sabores.jpg" alt="Elegir dos sabores"></td>
<td width="25%"><img src="capturas/cel-antojitos.jpg" alt="Sumar antojitos"></td>
<td width="25%"><img src="capturas/cel-ticket.jpg" alt="Ticket del pedido"></td>
<td width="25%"><img src="capturas/cel-pedido.jpg" alt="Datos y envío por WhatsApp"></td>
</tr>
<tr valign="top">
<td><b>1. Elige</b><br>Alitas o boneless, el tamaño y hasta dos sabores. El plato cambia con cada salsa y si escoges dos se ve mitad y mitad.</td>
<td><b>2. Suma antojitos</b><br>Van con todo o sin lo que no te guste, por ejemplo sin cebolla.</td>
<td><b>3. Revisa el ticket</b><br>Todo cae en el mismo ticket, con el total y las promos ya aplicadas.</td>
<td><b>4. Manda por WhatsApp</b><br>Pones tu nombre y dirección, y el mensaje se escribe solo. Si te equivocas tienes 5 minutos para corregirlo.</td>
</tr>
</table>

En laptop el ticket se queda a un lado mientras vas bajando.

<img src="capturas/pagina-orden.jpg" alt="Arma tu orden en laptop con el ticket a un lado" width="100%">

## Lo que Pao cambia, la página lo muestra

Pao entra a su panel desde el celular o la laptop, y lo que cambia ahí se ve al momento en la página.

<table>
<tr><th width="50%">En el panel</th><th width="50%">En la página</th></tr>
<tr>
<td><img src="capturas/panel-promos.jpg" alt="Promos en el panel"></td>
<td><img src="capturas/pagina-promos.jpg" alt="Promos como cupones en la página"></td>
</tr>
<tr><td colspan="2">Las promos se arman como una frase, por ejemplo “Boneless grande a $159”, y en la página salen como cupón. El ticket cobra el descuento solo, sin códigos.</td></tr>
<tr>
<td><img src="capturas/panel-menu.jpg" alt="Menú en el panel"></td>
<td><img src="capturas/pagina-antojitos.jpg" alt="Antojitos en la página"></td>
</tr>
<tr><td colspan="2">Precios, productos nuevos, lo que lleva cada antojito y lo que se agotó hoy, que vuelve solo al otro día.</td></tr>
</table>

## Su negocio en números

Al entrar ve si la página está abierta, cuántos pedidos le faltan por confirmar y qué se agotó. El letrero de abierto sigue su horario solo, pero ella lo puede voltear cuando quiera.

<img src="capturas/panel-inicio.jpg" alt="Inicio del panel" width="100%">

<table>
<tr>
<td width="50%"><img src="capturas/panel-pedidos.jpg" alt="Pedidos de hoy"></td>
<td width="50%"><img src="capturas/panel-historial.jpg" alt="Historial con ganancia"></td>
</tr>
<tr valign="top">
<td><b>Pedidos de hoy</b><br>Los de la página llegan en vivo y ella los marca como entregados o “no se hizo”. Igual puede agregar las ventas que le llegan por llamada o en persona.</td>
<td><b>Historial</b><br>Ventas menos gastos por mes, año o fechas, lo más vendido, los sabores favoritos y descarga a Excel.</td>
</tr>
<tr>
<td><img src="capturas/panel-gastos.jpg" alt="Gastos del mes"></td>
<td><img src="capturas/panel-sabores.jpg" alt="Sabores con su picor"></td>
</tr>
<tr valign="top">
<td><b>Gastos</b><br>Lo que compra, a quién y cómo pagó, para que el historial diga cuánto le quedó de verdad.</td>
<td><b>Sabores</b><br>Cada sabor con su foto, su nivel de picor y si aplica para alitas, boneless o los dos.</td>
</tr>
</table>

Y todo funciona igual en el celular, que es donde más lo usa.

<table>
<tr>
<td width="33%"><img src="capturas/cel-panel-inicio.jpg" alt="Panel en celular, inicio"></td>
<td width="33%"><img src="capturas/cel-panel-pedidos.jpg" alt="Panel en celular, pedidos"></td>
<td width="33%"><img src="capturas/cel-panel-historial.jpg" alt="Panel en celular, historial"></td>
</tr>
</table>

## Por dentro

Está hecho con React 19, TypeScript, Vite y Tailwind CSS 4. Los datos, el login de Pao, las fotos y los pedidos en vivo van en Supabase, y la página se publica en Cloudflare Pages. El diseño es propio, sin librerías de componentes, y el Excel se genera en el navegador.

```mermaid
flowchart LR
    C[Cliente] --> P[Página de pedidos]
    P -- pedido --> DB[(Supabase)]
    P -- mensaje con su ticket --> W[WhatsApp del negocio]
    D[Pao] --> A[Panel]
    A -- menú, promos y gastos --> DB
    DB -- pedidos en vivo --> A
```

Cuidé la seguridad porque se manejan datos de clientes. Solo Pao puede editar el menú o ver los pedidos, los totales se revisan en el servidor y no en el navegador, hay un límite de pedidos para evitar abusos y los datos personales de los pedidos se borran a los 90 días. Además tiene aviso de privacidad y términos conforme a la ley mexicana.

---

Hecho por **Jose Juan Juarez Martinez** · [Portafolio](https://zerofuann.vercel.app) · [LinkedIn](https://www.linkedin.com/in/josejuanjuarezmartinez)

<sub>Las capturas usan pedidos, clientes, gastos y promos de ejemplo. La marca, el logo y las fotos son de Alitas Lita y se muestran con su permiso. © 2026 Jose Juan Juarez Martinez. Todos los derechos reservados.</sub>
