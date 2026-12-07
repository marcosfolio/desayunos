---
title: "La Compra Healthy: menus con productos de supermercados espanoles"
template: brief
version: 1.3.0
status: final
created: "2026-12-01"
updated: "2026-12-01"
mode: freeform
sources:
  - ../../README.md
---

# La Compra Healthy: menus con productos de supermercados espanoles

## Executive summary
La Compra Healthy quiere ayudar a personas en Espana que buscan comer mas sano a organizar una compra semanal con productos concretos de supermercados espanoles y, a partir de ella, generar menus diarios faciles y rapidos de preparar. El punto de partida es una dificultad vivida por su creador: organizar la compra para poder elaborar las comidas. Cada dia cubriria desayuno, almuerzo, comida, merienda y cena, con raciones y calorias por comida y un total diario. La propuesta amplia una aplicacion ya existente: hoy cuenta con generacion y composicion de menus, pero varias vistas dependen de un catalogo local. Ahora conviene probar si el flujo de compra a menu resuelve el problema y verificar una fuente sostenible de datos de supermercados; no se ha demostrado demanda mas alla del caso del creador.

## Problem
El creador del proyecto describe una dificultad propia: organizar la compra semanal para elaborar menus saludables. Busca comidas faciles de preparar que no requieran mucho tiempo. Es evidencia de una necesidad personal, no aun de demanda entre otras personas; faltan ejemplos externos y conocer como resuelven hoy la compra y la preparacion.

## Solution
Una aplicacion web que propone una compra semanal de productos identificables de supermercados espanoles y, con esos productos, genera cada dia desayuno, almuerzo, comida, merienda y cena faciles y rapidos de preparar. Muestra las cantidades usadas, las calorias de cada comida y el total del dia; aplica criterios nutricionales que habra que definir y validar, incluidos azucar y grasas saturadas. El calculo debe usar la racion consumida, no solo los valores por 100 g del envase.

## What makes it different
**Propuesta por comprobar:** partir de una compra semanal de productos concretos y reutilizarlos en menus diarios rapidos, en lugar de ofrecer solo ideas de recetas o alimentos genericos. Aun no se ha comparado esta experiencia con las alternativas que utiliza el publico objetivo ni se sabe que motivo le haria cambiar.

## Who it serves
Personas en Espana que quieren comer mas sano, necesitan organizar la compra de la semana y prefieren comidas sencillas que no lleven mucho tiempo. El primer caso conocido es el propio creador; no se presupone una necesidad deportiva ni un objetivo de perdida de peso para la primera version.

## Success criteria
En una prueba con personas del publico objetivo, observar si pueden convertir la compra propuesta en comidas diarias que les resulten viables de preparar; registrar donde abandonan, si encuentran los productos y si entienden las raciones y las calorias por comida y por dia. Antes del piloto, acordar una medida de tiempo y criterios de exito y abandono; no hay metas numericas confirmadas.

## Scope
- **Primera version:** propuesta de compra para una semana con productos concretos de supermercados de Espana; generacion posterior de menus diarios con esos productos, cinco comidas sencillas por dia, raciones y calorias por comida y por dia.
- **Por definir antes de construir:** si la compra se realiza en una o varias cadenas, como se calculan las cantidades necesarias antes de generar los menus, fuente y condiciones de uso de datos, disponibilidad y mantenimiento, umbrales nutricionales y tratamiento de datos incompletos.
- **Despues:** objetivos caloricos personalizados, menus para perder peso y opciones orientadas al deporte.

## Vision
Si la propuesta resulta util, permitir objetivos caloricos y enfoques para distintos estilos de vida sin confundir un menu orientativo con asesoramiento nutricional individualizado.

## Open questions
- **Producto:** decidir como estimar cantidades de la compra semanal antes de concretar los menus diarios y como gestionar sobrantes o faltantes. Revisar al definir la experiencia.
- **Usuario/producto:** decidir si la compra semanal debe poder hacerse en una sola cadena o combinar varias. Revisar al elegir los primeros supermercados.
- **Producto:** comprobar con otras personas si comparten esta dificultad y cuanto tiempo les supone. Revisar antes de afirmar que existe demanda amplia.
- **Usuario:** indicar que alternativas usa ese perfil y que le haria cambiar. Revisar antes de afirmar diferenciacion.
- **Producto:** acordar como medir utilidad y abandono en una primera prueba con usuarios. Revisar antes de decidir el alcance del piloto.
- **Producto/datos:** verificar una fuente sostenible y permitida de productos y nutricion de supermercados espanoles, incluidos raciones, actualizacion y valores faltantes. Revisar antes de comprometer la integracion.
- **Nutricion:** fijar criterios y umbrales aplicables a azucar y grasas saturadas, y determinar como validar el conjunto del menu. Revisar antes de recomendar menus como saludables.
