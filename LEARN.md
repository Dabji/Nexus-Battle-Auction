# 🎓 Aprende con Auction / Learn with Auction

> **ES:** Guía de estudio del repositorio: el reto, las decisiones y ejercicios para practicar.
> **EN:** A study guide to this repository: the challenge, the decisions and exercises to practice.

---

# 🇪🇸 Español

**Auction** forma parte de **Nexus Battles VI**, un videojuego web construido por 18 estudiantes de la **Universidad Pontificia Bolivariana (UPB)** entre agosto y octubre de 2026. Esta guía explica qué se puede aprender de él, aunque no conozcas el resto del proyecto.

## 🎯 El reto

> ¿Cómo vender un objeto al mejor postor cuando dos personas pujan en el mismo instante?

## Paso 1: Ordenar en un solo punto

La fila de la subasta se bloquea durante la puja. La segunda espera, ve el nuevo precio y decide con datos reales.

> **Aprendizaje clave:** para ordenar eventos simultáneos hace falta un único árbitro.

## Paso 2: Reservar en lugar de cobrar

Una puja no gasta créditos: los reserva con fecha de caducidad. Si pierdes, vuelven; si algo falla, caducan.

> **Aprendizaje clave:** una reserva que caduca se recupera sola de los errores.

## Paso 3: Avisar poco y consultar después

El mensaje en vivo no lleva el estado completo, solo la señal de que cambió.

> **Aprendizaje clave:** es más fácil tener un aviso pequeño y correcto que uno grande y viejo.

## 🧪 Ejercicios

1. Busca `skipLocked` y explica qué pasaría con dos copias del servicio sin él.
2. Simula en papel dos pujas automáticas con límites de 300 y 500. ¿En cuánto termina?
3. Escribe una prueba que cierre dos veces la misma subasta.

## 📚 Para seguir

- El [README](README.md) cuenta qué hace el proyecto y cómo ejecutarlo.
- La [guía técnica](docs/guia-tecnica.md) entra en el detalle.
- Las decisiones de arquitectura de todo el juego están en [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).

---

---

# 🇺🇸 English

**Auction** is part of **Nexus Battles VI**, a browser game built by 18 students at **Universidad Pontificia Bolivariana (UPB)**, Colombia, between August and October 2026. This guide covers what you can learn from it, even if you do not know the rest of the project.

## 🎯 The challenge

> How do you sell to the highest bidder when two people bid at the same instant?

## Step 1: Order everything at one point

The auction row is locked during a bid. The second one waits, sees the new price and decides with real data.

> **Key takeaway:** ordering simultaneous events takes a single referee.

## Step 2: Hold instead of charge

A bid does not spend credits: it holds them with an expiry. If you lose they come back; if something fails, they expire.

> **Key takeaway:** a hold that expires recovers from errors on its own.

## Step 3: Signal little, fetch later

The live message does not carry the full state, only the news that it changed.

> **Key takeaway:** a small correct signal beats a large stale one.

## 🧪 Exercises

1. Find `skipLocked` and explain what two copies of the service would do without it.
2. Simulate two auto-bids on paper with limits of 300 and 500. Where does it end?
3. Write a test that settles the same auction twice.

## 📚 Keep going

- The [README](README.md) has an English summary and how to run the project.
- The game's architecture decisions, in Spanish, live in [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).
