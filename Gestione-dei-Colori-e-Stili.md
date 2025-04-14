## **Panoramica**
La gestione dei colori e degli stili è un elemento fondamentale del progetto, poiché garantisce coerenza visiva all'interno di ciascun template e facilita la personalizzazione. I colori e gli stili sono gestiti tramite un approccio modulare che combina **variabili CSS**, **Tailwind CSS** e **styled-components**.

---

## **1. Variabili CSS Dinamiche**
Ogni template ha un file `GlobalStyle.tsx` nella cartella `styles/` che ridefinisce le variabili CSS globali (`--primary`, `--secondary`, ecc.) in base alla configurazione del template (`config.js`). Queste variabili vengono utilizzate per applicare i colori dinamici del template.

### **Come Funziona**
- Le variabili CSS sono definite nel file `globals.css` di ogni template:
  ```css
  :root {
    --foreground-rgb: 0, 0, 0;
    --background-start-rgb: 214, 219, 220;
    --background-end-rgb: 255, 255, 255;
    --primary: #F6D1C1;
    --secondary: #FFF9F4;
    --tertiary: #D8CFC4;
  }

  @media (prefers-color-scheme: dark) {
    :root {
      --foreground-rgb: 255, 255, 255;
      --background-start-rgb: 0, 0, 0;
      --background-end-rgb: 0, 0, 0;
    }
  }

  body {
    color: rgb(var(--foreground-rgb));
    background: linear-gradient(
        to bottom,
        transparent,
        rgb(var(--background-end-rgb))
      )
      rgb(var(--background-start-rgb));
  }
  ```
N.B.: I colori delle variabili CSS sono uguali a quelli definiti in `config.js` del template, e sono inseriti in automatico da Plop.
- Il file `GlobalStyle.tsx` carica dinamicamente queste variabili in base alla configurazione del template corrente (`templateConfig.colors`).

### **Vantaggi**
- **Personalizzazione**: Ogni template può avere i propri colori specifici senza influenzare gli altri.
- **Flessibilità**: I colori possono essere modificati facilmente nel file `config.js` del template.
- **Coerenza**: Le variabili CSS vengono utilizzate in tutto il progetto, garantendo uniformità.

---

## **2. Integrazione con Tailwind CSS**
Tailwind CSS è configurato per utilizzare le variabili CSS definite nei template. Questo permette di usare i colori dinamici direttamente nelle classi Tailwind.

#### **Configurazione in `tailwind.config.js`**
Il file `tailwind.config.js` contiene una configurazione speciale per i colori principali (`primary`, `secondary`, `tertiary`), che tiene conto delle variabili CSS definite nei template:

```javascript
theme: {
  extend: {
    colors: {
      primary: {
        DEFAULT: 'var(--primary)', // ATTENZIONE: questi colori verranno applicati anche alle componenti ShadCN
        // Per ripristinare il colore originale reinserire: hsl(var(--primary))
        foreground: 'hsl(var(--primary-foreground))',
      },
      secondary: {
        DEFAULT: 'var(--secondary)', // ATTENZIONE: questi colori verranno applicati anche alle componenti ShadCN
        // Per ripristinare il colore originale reinserire: hsl(var(--secondary))
        foreground: 'hsl(var(--secondary-foreground))',
      },
      tertiary: {
        DEFAULT: 'var(--tertiary)', // ATTENZIONE: questi colori verranno applicati anche alle componenti ShadCN
        // Per ripristinare il colore originale reinserire: hsl(var(--tertiary))
        foreground: 'hsl(var(--tertiary-foreground))',
      },
    },
  },
},
```

### **Funzionamento**
- Le variabili CSS definite nei file `globals.css` di ciascun template (`--primary`, `--secondary`, ecc.) vengono automaticamente utilizzate da Tailwind CSS.
- Questo meccanismo garantisce che i colori dinamici siano coerenti sia nei componenti globali che nei componenti ShadCN.

#### **Attenzione ai Componenti ShadCN**
- I componenti ShadCN utilizzano di default i colori definiti in `tailwind.config.js`.
- Se si desidera ripristinare i colori originali di ShadCN, è possibile sostituire `var(--primary)` con `hsl(var(--primary))` o altre varianti compatibili.

---

## **3. Styled Components**
Styled Components viene utilizzato per gestire i colori dinamici nei componenti React. Il file `GlobalStyle.tsx` utilizza `createGlobalStyle` per applicare le variabili CSS a livello globale.

### **Ruolo di `GlobalStyle.tsx`**
- Il file `GlobalStyle.tsx` carica dinamicamente le variabili CSS del template corrente:
  ```tsx
  import { createGlobalStyle } from 'styled-components';
  import { templateConfig } from '@pizzeria/config';

  export const GlobalStyle = createGlobalStyle`
    :root {
      --primary: ${templateConfig.colors.primary};
      --secondary: ${templateConfig.colors.secondary};
      --tertiary: ${templateConfig.colors.terziary};
    }
  `;
  ```
- Questo assicura che le variabili CSS vengano aggiornate automaticamente quando si passa da un template all'altro.
- Senza questa configurazione, i colori non verrebbero applicati correttamente, ad esempio entrando nel template I verrebbero applicati i colori del template I, poi entrando nel template II rimarrebbero i colori del template I. Questa componente invece permette di caricare i colori del template corrente.
N.B.: Non è necessario importare `GlobalStyle.tsx` in ogni file, poiché viene caricato automaticamente nel layout del template.
N.B.: Si tratta di una client component

### **Vantaggi**
- **Sincronizzazione Automatica**: Le variabili CSS vengono aggiornate dinamicamente in base al template corrente.
- **Integrazione con Tailwind**: Tailwind CSS utilizza le variabili CSS caricate da `GlobalStyle.tsx`.

---
