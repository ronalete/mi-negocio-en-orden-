# Proyecto: "Mi Negocio en Orden" (nombre provisional, cámbialo cuando quieras)

App web sencilla para que negocios pequeños en Colombia dejen de llevar el inventario y las ventas a mano.

---

## Cómo usar este documento

Este es el cerebro del proyecto. Cuando abras **Claude Code**, dale este archivo como contexto y pídele construir **solo la Fase 1**. No intentes hacer todo de una. Cuando la Fase 1 funcione y se vea bien, seguimos con la siguiente.

---

## Contexto

- **Quién lo construye:** soy principiante en programación y voy a construir esto con la ayuda de Claude Code. No tengo presupuesto, así que todo debe hacerse con herramientas gratuitas.
- **Para quién es:** negocios pequeños en Colombia (tiendas de barrio, emprendimientos, venta de ropa, comida, etc.) que hoy llevan su inventario y sus ventas en un cuaderno o en Excel a mano, y que no pagan software caro como Alegra o Siigo por el costo.
- **El modelo de negocio:** yo les ofrezco un servicio. Les dejo este sistema funcionando para organizar su inventario y sus ventas, y aparte los habilito en la **facturación electrónica gratuita de la DIAN**. Esta app NO es el motor de facturación: es la herramienta de gestión que va al lado.

---

## Principio rector (lo más importante)

**Empezar pequeño. Un bisturí, no una navaja suiza.** Nada de construir un sistema gigante que maneje toda la empresa. Una rebanada chiquita que funcione, que se vea bien y que se pueda mostrar a un negocio real. Lo demás se agrega después, según lo que pidan los primeros clientes.

---

## Qué NO vamos a construir (fuera de alcance, por ahora)

- ❌ El motor de emisión de factura electrónica ante la DIAN (firma digital, CUFE, validación en tiempo real). Eso es regulado y arriesgado. La facturación legal se hace por la **herramienta gratuita de la DIAN**, como parte del servicio aparte.
- ❌ Nómina y recursos humanos.
- ❌ Manejo de varias empresas o usuarios complejos.
- ❌ "Una app que maneje toda la empresa" (un ERP). Esa es la trampa que hunde a los que empiezan.

---

## Objetivo de la Versión 1 (MVP)

Una app web sencilla, pensada para usarse desde el celular y en español, donde el dueño de un negocio pueda:

1. **Registrar sus productos:** nombre, precio de venta y cantidad en inventario.
2. **Registrar una venta:** elegir uno o varios productos con sus cantidades. La app calcula el total y descuenta automáticamente del inventario.
3. **Ver el resumen del día:** cuánto vendió hoy y qué productos están quedando con poco stock (una alerta sencilla).

Eso es todo en la Versión 1. Si funciona, agregamos lo demás.

---

## Detalle de funciones de la Versión 1

- **Productos:** agregar, editar y borrar productos (nombre, precio, cantidad).
- **Registrar venta:** seleccionar productos + cantidad → mostrar total → guardar la venta → descontar del inventario.
- **Resumen del día:** total vendido hoy, número de ventas, y lista de productos con stock bajo (por ejemplo, menos de 5 unidades).
- **Interfaz:** limpia, simple, optimizada para celular, en español, fácil para alguien que no es de tecnología.

---

## Stack sugerido (gratis y amigable para principiante)

- **Fase 1 (prototipo para mostrar rápido):** una app web sencilla. Claude Code la arma. Los datos se guardan localmente para empezar sin costo ni complicaciones.
- **Fase 2 (para uso real de un negocio):** agregar una base de datos en la nube **gratuita** (por ejemplo Supabase, plan gratis) para que los datos no se pierdan y queden seguros.
- Que Claude Code se encargue de la configuración técnica y me vaya explicando cada parte de forma simple, porque soy principiante.

---

## Roadmap por fases

- **Fase 1:** productos + registrar venta + resumen del día. ← *empezar por aquí.*
- **Fase 2:** base de datos en la nube (datos seguros y que no se pierden).
- **Fase 3:** reportes por semana/mes y exportar a Excel.
- **Fase 4:** lo que pidan los primeros negocios reales. Ellos mandan.

---

## Primer encargo para Claude Code

> "Léete este documento. Vamos a construir **solo la Fase 1** de la app. Soy principiante, así que explícame cada paso de forma simple y no construyas nada de lo que está en 'fuera de alcance'. Empieza creando la pantalla de **productos** (agregar, editar, borrar). Cuando esté lista y la probemos, seguimos con la de **ventas**."
