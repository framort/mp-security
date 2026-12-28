# MP-Security

**Un antifurto costruito da zero, che avvisa anche quando è lui a stare male.**

> Il codice è privato: queste immagini sono ricostruzioni: render di una casa inventata e dati inventati.

![MP-Security](immagini/copertina.jpg)

**Prova il principio dal vivo:** [mini-antifurto](https://github.com/framort/mini-antifurto) è un piccolo antifurto simulato, scritto apposta, con il codice aperto e una [pagina da provare](https://framort.github.io/mini-antifurto/). Regole e tempi sono di esempio.

## Cosa risolve

Molti impianti pronti hanno tre difetti che si scoprono dopo: suonano quando non serve, non dicono cosa è successo e, quando smettono di funzionare, non lo dicono.

L’ultimo è il più grave. Un antifurto muto sembra identico a un antifurto tranquillo.

## Come funziona

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="immagini/schema-scuro.svg">
  <img src="immagini/schema-chiaro.svg" width="560" alt="Schema: telecamere e presenze, centro di casa, app, sirena, registro e sonda esterna">
</picture>
</p>

1. Le telecamere distinguono una persona da un veicolo.
2. Il centro di casa decide in base al modo scelto: di notte non vale quello che vale quando non c’è nessuno.
3. L’app Android avvisa a tutto schermo, con il video dentro l’avviso, e si sblocca con l’impronta.
4. Una sonda che sta fuori dall’impianto avvisa se l’impianto smette di rispondere.

<p align="center">
<img src="immagini/1-allarme.webp" width="410" alt="Mockup: telefono con l’avviso di allarme e la telecamera notturna">
<img src="immagini/3-stato.webp" width="410" alt="Mockup: telefono con i modi della casa e la salute dell’impianto">
</p>

<picture>
  <source media="(max-width: 600px)" srcset="immagini/2-console-stretto.webp">
  <img src="immagini/2-console.webp" width="100%" alt="Mockup: computer con le telecamere dal vivo e gli eventi">
</picture>

<picture>
  <source media="(max-width: 600px)" srcset="immagini/4-registro-stretto.webp">
  <img src="immagini/4-registro.webp" width="100%" alt="Mockup: registro dei falsi allarmi con il motivo">
</picture>

<p align="center">
<img src="immagini/5-impianto-muto.webp" width="410" alt="Mockup: notifica che l’impianto non risponde">
</p>

## Scelte tecniche, in parole semplici

| Scelta | Perché |
|---|---|
| Due fonti indipendenti per l’inserimento automatico | Se una sbaglia, i controlli impediscono di inserire quando non si deve. |
| La sirena ha un tempo massimo | Non deve poter suonare all’infinito. |
| Il falso allarme chiede il motivo | Le regole si correggono sui fatti, non a sensazione. |
| Resta scritto chi ha disinserito e quando | Si ricostruisce cosa è successo. |
| La sentinella sta fuori dall’impianto | Ciò che è rotto non può avvisare di essere rotto. |
| App Android scritta apposta (Kotlin, Jetpack Compose) | L’avviso deve arrivare anche a telefono bloccato. |
| 70 test automatici sull’app | Se non passano, l’app non viene nemmeno costruita. |

## Cosa ho imparato

- Il guasto peggiore è quello silenzioso: va progettato prima degli allarmi.
- Un avviso inutile oggi è un avviso ignorato domani.
- «Dovremmo avere un backup» non è una risposta. Rimettere in piedi il sistema, cronometro alla mano, sì.

## Crediti

Le viste delle telecamere sono render fatti apposta (Blender), con materiali CC0 di [Poly Haven](https://polyhaven.com) e [ambientCG](https://ambientcg.com).

---

Di [Francesco Mortillaro](https://github.com/framort) · [mp-software.org](https://mp-software.org)
