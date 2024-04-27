**Análisis**

Descripción del sistema

De acuerdo a la Especificación de Requisitos del Sistema, el sistema permitirá al usuario administrador tener conocimiento de cuáles son los pedidos, acceder al historial de ventas, dar de alta productos y poner en oferta ciertos productos por tiempo determinado. A su vez permitirá al usuario cliente, registrarse en el sitio, navegar por un catálogo, seleccionar productos para realizar el pedido y elegir la forma de pago.


**Límites del sistema**

El programa no permitirá al usuario cliente hacer modificaciones sobre ofertas
El programa no permitirá al administrador crear combos
El usuario cliente solo podrá contactar con el administrador a través del formulario de contacto
No permitirá que los usuarios borren sus cuentas
Los artículos son productos sellados, no es posible mezclar sabores, agregar o quitar los de un artículo.
No se soportará precio de compra por debajo del establecido en el sitio.

**Definición del modelo del sistema**

* Usuario: Existen 2 tipos de usuarios en el sistema, a saber:
* Administrador (único en el sistema y que tiene jerarquía de administrador, creado al momento de instalar el sistema)
* Cliente (cuyas cuentas son creadas por los clientes mediante la página de registro).
* Artículo: Un artículo representa un objeto presentado por el Administrador, ingresado al sistema para su venta.
* Oferta: Artículos puestos a un precio menor por tiempo determinado.
* Venta: Transacción por la cual el cliente, luego de elegir el artículo, confirmar el pedido y realizar el pago.

**Secciones**

[Mapa del sitio](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/wiki/Mapa-del-sitio)
[Diagrama de clases](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/wiki/Diagrama-de-clases)
[diagrama relacional](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/wiki/Diagrama-Relacional)
[Diagrama entidad-relación](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/wiki/Diagrama-Entidad-Relaci%C3%B3n)
[Diagrama de casos de uso](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/wiki/Diagrama-de-Casos-de-Uso)