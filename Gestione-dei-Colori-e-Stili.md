## **Panoramica**

Questa documentazione descrive il sistema di stili e temi utilizzato nel progetto, pensato per supportare **template completamente diversi tra loro**, mantenendo però una base tecnica comune.

Il cuore del sistema è basato su:

- **Tailwind CSS** per la parte utility-first
- **Variabili CSS (HSL)** per gestire i colori in modo dinamico
- **ShadCN/UI** per componenti riutilizzabili e facilmente tematizzabili

### 🎯 Obiettivo principale

Permettere a ogni template (`evento`, `estetista`, `associazione`, ecc.) di mostrarsi con un proprio look-and-feel distintivo — colore, font, layout — senza duplicazioni di codice e mantenendo pulitezza architetturale.

### 💡 Perché lo abbiamo fatto così?

La scelta di usare variabili HSL + Tailwind permette una personalizzazione avanzata dei colori senza dover ridefinire manualmente ogni classe. Inoltre, grazie al wrapping tramite classi come `.template-evento`, possiamo applicare stili specifici solo laddove necessario, evitando conflitti globali.

---

## 🛠️ Tecnologie utilizzate

Questo sistema tematico si basa su una combinazione mirata di strumenti moderni e flessibili:

### ✅ Next.js (App Router)

Supportiamo la nuova App Router di Next.js, dove i template sono organizzati in sotto-directory e caricati dinamicamente tramite `[slug]`.

### ✅ Tailwind CSS

Usiamo Tailwind come framework principale per gli stili. I colori e le utility vengono estesi per supportare i temi definiti con CSS variables.

> 🔧 Configurazione speciale:  
Tailwind è configurato per riconoscere i colori tramite `hsl(var(--nome))`, grazie all’estensione nel file `tailwind.config.js`. Questo approccio è ispirato alla struttura di ShadCN/UI.

### ✅ ShadCN/UI

I componenti dell’app seguono lo stile di ShadCN/UI, che a sua volta si basa su Radix UI e Tailwind.  
ShadCN fornisce componenti stilizzabili che reagiscono automaticamente ai cambiamenti delle variabili CSS.

Esempio: Cambiando `--primary` in un tema, tutti i componenti che usano `bg-primary` cambieranno colore.

### ✅ Mix tra Tailwind e CSS custom

Oltre alle utility class, alcuni stili complessi (come gradienti o animazioni) vengono definiti direttamente in file CSS dedicati, usando sempre le stesse variabili.

---

#. 🎨 Architettura del sistema

### 🔄 Cos’è un “tema” in questo sistema?

Un "tema" rappresenta l’insieme degli stili che vengono applicati a un singolo template (`evento`, `estetista`, ecc.).  
Ogni tema ha:

- Un proprio file CSS (`style.css`)
- Una classe wrapper nel file style.css (`template-evento`, `template-estetista`)
- Una palette di colori definita con variabili HSL

### 🧩 Come funziona il caricamento

1. Tutti i file tema vengono importati in anticipo nel file globale (`globals.css`)
2. Grazie a `@layer`, i temi non si sovrappongono tra loro
3. Solo quando la classe wrapper è presente nel DOM, le regole definite in quel tema diventano attive

Esempio:
```tsx
<div className="template-evento">
  <Button>Cliccami</Button>
</div>
```

In questo caso, il button userà il colore `--primary` definito nel file di stile dell'evento.

---

### ⚙️ Struttura logica

```
app/
 └── globals.css         ← importa tutti i temi
/template
   └── evento/
         └── app/
              └── layout.tsx    ← usa className="template-evento"
         └── styles/
              └── themes.css    ← definisce --background, --primary, ecc.
```

