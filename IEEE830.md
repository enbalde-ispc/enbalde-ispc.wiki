---

# Especificación de requisitos de software
Proyecto: sitio de e-commerce para Heladería "EnBalde"

-2023-

***

***


# 1. Introducción
Este documento es una Especificación de Requisitos de Software (ERS) para el Sistema de Información para la gestión de procesos y control de un sitio e-commerce. Esta especificación se ha estructurado basándose en las directrices dadas por el estándar IEEE Práctica Recomendada para Especificaciones de Requisitos de Software ANSI/IEEE 830, 1998.
## 1.1 Propósito
El presente documento tiene como propósito definir las especificaciones funcionales para el desarrollo de un sistema de información web e-commerce que permitirá al usuario (administrador, ver [Definiciones, acrónimos y abreviaturas](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/wiki/IEEE830#15-definiciones-acr%C3%B3nimos-y-abreviaturas)) tener conocimiento de cuales son los pedidos, acceder al historial de ventas, dar de alta productos y poner en oferta ciertos productos por determinado tiempo. A su vez permitirá al usuario (cliente, ver [Definiciones, acrónimos y abreviaturas](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/wiki/IEEE830#15-definiciones-acr%C3%B3nimos-y-abreviaturas)) registrarse en el sitio, navegar por un catálogo, seleccionar productos para realizar el pedido y elegir la forma de pago.
## 1.3 Limitaciones
El programa no permitirá al usuario cliente hacer modificaciones sobre ofertas.
El usuario cliente solo se podrá contactar con el administrados a través del formulario de contacto.
El programa no permitirá al administrador crear combos.
No se soportará precio de compra por debajo del establecido en el sitio.
El programa no permitirá que los usuarios borren sus cuentas.
Los artículos son productos sellados, no es posible mezclar sabores, agregar o quitarlos de un artículo.
## 1.4 Personal involucrado
| Nombre | Rol | Categoria Profesional | Responsabilidad | Información de contacto
| - | - | - | - | - |
| Natalia Alvarez Desarrolladora / Scrum Master | FullStack | Desarrollo / Coordinación | natalia.humanista@gmail.com |
| Roberto Alfonso | Desarrollador | FullStack |Desarrollo y Testing| rpgrca@gmail.com |
| Braian Axel Troncoso | Desarrollador | FullStack | Desarrollo y Testing | troncosobraianaxel@gmail.com |
| Brian Almada | Desarrollador | FullStack | Desarrollo | brianalexisalmada84@gmail.com |
| Claudia Bottero | Desarrolladora | FullStack | Desarrollo | clotibottero@yahoo.com.ar |
| Ahumada María Celeste | Desarrolladora | FullStack | Desarrollo | ahumadamariaceleste@gmail.com |
| Karina Alejandra Acevedo | Desarrolladora | FullStack  | Desarrollo | acevedokarinaalejandra@gmail.com |
| Tamara Arias | Desarrolladora | FullStack | Desarrollo | tamsarias@gmail.com|


## 1.5 Definiciones, acrónimos y abreviaturas

| Nombre | Descripción |
| - | - |
| ERS | Especificación de Requisitos de Software |
| RF | Requerimiento Funcional |
| RNF | Requerimiento No Funcional |
| Administrador | Persona que utilizará el sistema para gestionar altas y bajas de productos y de ofertas |
| Cliente | Persona que utilizará el sistemas para realizar compras |
| Artículos | Productos que se venden |
| Oferta | Artículos puestos a un precio menor por determinado tiempo |
| Venta | Transacción por la cual el cliente paga |

## 1.6 Referencias Título del Documento
	
| Título del Documento | Referencia |
| - | - |
| Standard IEEE 830 - 1998 | IEEE |


## 1.7 Resumen
Este documento consta de 3 (tres) secciones. Esta sección es la Introducción y proporciona una visión general de la ERS. En la sección 2 se da una descripción general del sistema, con el fin de conocer la perspectiva del producto, las características de los usuarios, restricciones, supuestos y dependencias que afectan al desarrollo, sin entrar en excesivos detalles. En la sección 3 se definen los requisitos específicos que debe satisfacer el sistema, detalle de historias de usuarios (US) y de los diferentes Sprint.



***

# 2. Descripción General

## 2.1 Perspectiva del producto
El sistema será un producto diseñado para trabajar en entornos web. Contendrá autenticación de clientes, posibilidad de crear nuevos clientes, dar de alta productos, realizar compras.

## 2.2 Características de los usuarios

| Tipo de usuario | Formación | Actividades |
| - | - | - |
| Administrador | Manejo de herramientas informáticas | Control y manejo del sistema en general, alta, baja y modificación de productos. |
| Cliente |Manejo de entornos web | Revisar el catálogo, seleccionar productos, comprar productos, revisar compras, etc. |

## 2.3 Restricciones
*Interfaz para ser usada con internet.
*Lenguajes y tecnologías en uso: HTML, CSS, JavaScript, TypeScript, Python, Django y Angular.
*El sistema se diseñará según un modelo cliente/servidor.
*El sistema deberá tener un diseño e implementación sencillos, independiente de la plataforma o del lenguaje de programación.
*No se contemplan operaciones paralelas por fuera de las descriptas en el sistema.


***

# 3. Requisitos específicos

## 3.1 Product Backlog

* [#US01](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/14): Como usuario cliente nuevo cuando quiero usar el sitio entonces tengo que registrarme.

* [#US02](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/16): Como usuario cliente existente cuando quiero usar el sitio entonces tengo que loguearme con usuario y contraseña.

* [#US03](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/18): Como usuario administrador del sitio cuando quiero crear nuevos tipos de producto entonces utilizo la página de tipos de producto.

* [#US04](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/20): Como usuario administrador cuando quiero crear un nuevo producto entonces voy a la página de ABM de productos.

* [#US05](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/27) Como usuario cliente, si olvido mi contraseña quiero poder recuperarla

* [#US06](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/28) Como usuario cliente quiero tener la posibilidad de modificar datos de registración.

* [#US07](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/29) Como usuario cliente quiero tener acceso al catálogo.

* [#US08](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/34) Como usuario cliente, una vez en el catálogo quiero poder seleccionar entre el listado de productos a comprar.

* [#US09](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/35) Como usuario cliente quiero poder elegir la cantidad de artículos que voy a comprar.

* [#US10](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/38) Como usuario cliente, cuando quiero buscar un producto específico puedo utilizar "la lupita" de la barra de navegación para encontrarlo fácilmente.

* [#US11](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/39) Como usuario cliente, cuando quiero ver la información detallada de un producto puedo hacer clic en su imagen o nombre para acceder a su página individual.

* [#US12](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/40) Como usuario cliente, cuando quiero ver los productos que tengo en mi carrito puedo hacer click en el ícono del carrito en la esquina superior derecha de la pantalla.

* [#US13](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/41) Como usuario cliente, al finalizar compra, deseo ver la vista previa del carrito.

* [#US14](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/42) Como usuario cliente deseo poder modificar o eliminar los productos del carrito antes de finalizar la compra.

* [#US15](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/43) Como usuario cliente, cuando quiero realizar el pago de mi carrito de compras puedo hacer clic en el botón "Pagar" para ingresar mis datos de pago y completar la transacción.

* [#US16](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/44) Como usuario cliente deseo poder seleccionar la forma de pago.

* [#US17](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/46) Como usuario cliente quiero poder seleccionar entre retirar mi pedio en la tienda o solicitar delivery.

* [#US18](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/70) Como usuario cliente, una vez que finalice todos los pasos de la compra, quiero ver una notificación confirmando que la misma fue exitosa.

* [#US19](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/62) Como usuario cliente si quiero tomar contacto con el adminstrador debo completar el formulario de contacto

* [#US20](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/71) Como usuario administrador deseo tener acceso al listado de ventas.

* [#US21](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/72) Como usuario administrador quiero poder acceder al stock de productos.

## 3.2 Sprints
| Numero de Sprint | 0 |
| - | - | 
|Sprint Backlog | #US01, #US02, #US03, #US04, #US05, #US06, #US07, #US08, #US09, #US10, #US11, #US12, #US13, #US14, #US15, #US16, #US17, #US18, #US19, #US20, #US21 | 
| Responsabilidades | Delinear el trabajo del grupo. Crear historias de usuarios. Crear documentación y diagramas. Realizar la maquetación del sitio |
| Calendario | CIERRE: 21/04 /2023 | 
| Inconvenientes: | Varios integrantes del grupo no estuvieron presentes durante la mayor parte del sprint, por lo que no se le pudieron asignar tareas ni pudieron tomarlas - Baja de un participante en medio del sprint. | 


| Numero de Sprint | 1 |
| - | - | 
|Sprint Backlog | #US01, #US02, #US03, #US04, #US05, #US06, #US07, #US08, #US09, #US10, #US11, #US12, #US13, #US14, #US15, #US16, #US17, #US18, #US19, #US20, #US21 | 
| Responsabilidades | Crear SPA con módulos, componentes y sistema de ruteo en Angular - Navegabilidad - Script de base de datos |
| Calendario | CIERRE: 05/05/2023 | 
| Inconvenientes: | Integrantes ausentes - Un integrante abandonó el proyecto | 


| Numero de Sprint | 2 |
| - | - | 
|Sprint Backlog | #US01, #US02, #US03, #US04, #US05, #US06, #US07, #US08, #US09, #US10, #US11, #US12, #US13, #US14, #US15, #US16, #US17, #US18, #US19, #US20, #US21 // #TK86 a #TK115 | 
| Responsabilidades | Data Biding, Observables, Servicios, API Rest de prueba, programación reactiva asincrónica. Backend en Django: base de datos usando clases, sistema de usuarios, ABM utilizando panel de control de Django. |
| Calendario | CIERRE: 21/05/2023 | 
| Inconvenientes: | Integrantes ausentes. Material de estudio habilitado a destiempo - Dos integrantes abandonaron el proyecto. | 


| Numero de Sprint | 3 |
| - | - | 
|Sprint Backlog | #US01 a #US21 // #TK116 a #TK160 / #TK163 / #TK167 a #TK170 | 
| Responsabilidades | Formularios Reactivos. Conexión con el backend para el registro, inicio de sesión, productos y detalle de productos. Rutas protegidas según usuario. Definición de API Rest y endpoints para Login, Registro, ABM productos. |
| Calendario | CIERRE: 04/06/2023 | 
| Inconvenientes: | Integrantes ausentes. Material de estudio escaso y habilitado a destiempo. | 

| Numero de Sprint | 4 |
| - | - | 
|Sprint Backlog | #US01 a #US21 // #TK148 / #TK158 / #TK161 /#TK162 / #TK164 a #TK166 / #TK171 a #TK222 | 
| Responsabilidades | Funcionalidades completas (front + back integrado): Tablero de control para usuario-Simular pago con Api-Tablero de control para administrador-Actualizar IEEEE830/tablero Kanban/Wiki-Actualizar proyecto en GitHub-Demo final. |
| Calendario | CIERRE: 18/06/2023 | 
| Inconvenientes: | Integrantes ausentes. Material de estudio escaso y habilitado a destiempo. | 


***


### Observaciones:
Decidimos crear un proyecto desde cero dado que el proyecto anterior era de una naturaleza muy distinta (ya que una de las condiciones para la selección era que fuese un proyecto poco común, no simplemente "un carrito de compras"). El proyecto anterior era un el sistema de subastas, en el cual la venta no era posible si no había una puja, la puja no era posible si no había un lote y un lote no era posible si no existía un artículo. Para mantener la integridad del sistema, se decidió no agregar un e-commerce que permitiera ventas directas sin pujas. Agregar un e-commerce haría que existan ventas que romperían con esa regla fundamental de nuestro sistema, que existan ventas sin pujas, lo que habría requerido agregar una segunda tabla de ventas o código adicional para validar si la venta provenía de subasta o era directa. Esto hubiese complejizado el sistema, dejándolo muy difícil de testear. Debido al limitado tiempo con el que contamos para implementar la solución y para evitar complicaciones, se decidión que esta opción no era viable.