## **Panoramica**
Il progetto utilizza **path alias** configurati nel file `tsconfig.json` per semplificare l'importazione di file e risorse. Gli alias riducono la complessità dei percorsi relativi, rendendo il codice più leggibile e mantenibile. Di seguito viene descritto il ruolo di ciascun alias e come deve essere utilizzato.

---

## **Alias Disponibili**

1. **`@estetista/*`**
   - **Descrizione**: Puntano ai file specifici del template "estetista". Questo alias viene creato automaticamente da Plop quando si genera un nuovo template.
   - **Importanza**: È l'alias più importante e usato nel progetto, poiché permette di accedere a tutte le risorse specifiche di un template (es. configurazioni, componenti, stili).
   - **Utilizzo**: Utilizzato per importare risorse, componenti o configurazioni specifiche del template "estetista".
     ```typescript
     import { templateConfig } from '@estetista/config';
     ```
  N.B.: Plop crea automaticamente l'alias per il template corrente quando viene generato. Ad esempio, se si genera un template chiamato "pizzeria", l'alias sarà `@pizzeria/*`.
   ```typescript
   import { templateConfig } from '@pizzeria/config';
   ```

2. **`@app/*`**
   - **Descrizione**: Puntano ai file globali dell'app principale (es. routing, layout globale).
   - **Utilizzo**: Utilizzato per importare file dalla cartella `app/`, come pagine, layout o componenti globali.
     ```typescript
     import Header from '@app/components/Header';
     ```

3. **`@global-ui/*`**
   - **Descrizione**: Puntano ai componenti UI globali forniti da ShadCN (es. Button, Card, Dialog).
   - **Importanza**: È l'alias più usato nel progetto, poiché i componenti UI globali sono fondamentali per costruire interfacce coerenti.
   - **Utilizzo**: Utilizzato per importare componenti UI condivisi tra tutti i template.
     ```typescript
     import { Button } from '@global-ui/button';
     ```

4. **`@global-utils/*`, `@global-lib/*`, `@global-atoms/*`, `@global-molecules/*`, `@global-organisms/*`**
   - **Descrizione**:
     - `@global-utils/*`: Utility globali, come funzioni di validazione, formattazione o manipolazione dei dati.
     - `@global-lib/*`: Librerie globali, come moduli di terze parti o funzionalità personalizzate.
     - `@global-atoms/*`: Componenti atomici globali (es. pulsanti, icone).
     - `@global-molecules/*`: Molecole globali (es. header, footer, card).
     - `@global-organisms/*`: Organismi globali (es. griglie, sidebar).
   - **Importanza**: Questi alias sono stati definiti per completezza, ma difficilmente verranno utilizzati nel progetto attuale. La maggior parte delle esigenze è soddisfatta dagli alias `@estetista/*` e `@global-ui/*`.
   - **Utilizzo**: Se necessario, possono essere usati per importare risorse specifiche.
     ```typescript
     // Esempio di importazione di un'utility globale
     import { formatDate } from '@global-utils/date';

     // Esempio di importazione di un componente atomico globale
     import Icon from '@global-atoms/Icon';
     ```

5. **`@templates/*`**
   - **Descrizione**: Puntano alla cartella `templates/`, che contiene tutti i template disponibili.
   - **Importanza**: Questo alias è stato aggiunto per chiarezza e può essere utile per accedere a risorse comuni a tutti i template.
   - **Utilizzo**: Utilizzato per accedere a file o risorse condivise tra i template.
     ```typescript
     import { validTemplates } from '@templates/config/templates';
     ```

---

## **Linee Guida per l'Uso degli Alias**

1. **Preferisci gli Alias ai Percorsi Relativi**:
   - Evita di usare percorsi relativi lunghi (es. `../../../components/Button`) e preferisci sempre gli alias per migliorare la leggibilità del codice.

2. **Usa Alias Specifici per i Template**:
   - Per risorse specifiche di un template, usa l'alias corrispondente (es. `@estetista/*` per il template "estetista").

3. **Rispetta la Struttura del Progetto**:
   - Assicurati che le risorse siano organizzate correttamente nelle cartelle designate (es. `components/atoms/`, `templates/<nome-template>/`).

4. **Evita Sovrascritture Inutili**:
   - Usa i componenti globali (es. `@global-ui/*`) quando possibile. Sovrascrivi un componente globale solo se necessario e limitatamente al template specifico.

5. **Documenta Nuovi Alias**:
   - Se aggiungi nuovi alias nel file `tsconfig.json`, assicurati di documentarli in questa sezione per mantenere la coerenza del progetto.

---
