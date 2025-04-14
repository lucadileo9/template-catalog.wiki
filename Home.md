# **Template Catalog**

Benvenuto nella documentazione del **Template Catalog**, un sistema modulare progettato per creare e gestire template indipendenti basati su **Next.js**. Questo progetto è pensato per semplificare lo sviluppo di siti web simili ma distinti, garantendo coerenza, riusabilità e scalabilità.

---

## **Panoramica del Progetto**

Il **Template Catalog** è un sistema modulare che permette di creare e gestire template indipendenti (es. siti per pizzerie, centri estetici, ecc.). Ogni template è autosufficiente e può essere personalizzato facilmente senza influenzare gli altri. Il progetto si basa su tecnologie moderne come:

- **Next.js**: Framework React per il rendering lato server e il routing dinamico.
- **Tailwind CSS**: Libreria di utility-first per la gestione degli stili.
- **ShadCN**: Componenti UI riutilizzabili basati su Radix UI e Tailwind CSS.
- **Plop**: Strumento per la generazione automatica di template, pagine e componenti.

---

## **Perché Usare il Template Catalog?**

- **Modularità**: Ogni template è isolato e può essere sviluppato e personalizzato indipendentemente.
- **Automazione**: Strumenti come Plop semplificano la creazione di nuovi template, componenti e pagine.
- **Scalabilità**: La struttura del progetto è progettata per crescere insieme alle tue esigenze.
- **Coerenza**: L'uso di variabili CSS, Tailwind CSS e ShadCN garantisce un aspetto uniforme e coeso.

---

## **Indice della Documentazione**

Di seguito trovi un elenco delle principali sezioni della documentazione. Clicca su un titolo per accedere alla pagina corrispondente:

1. [Architettura del Progetto](Architettura-del-Progetto)
   - Panoramica della struttura del progetto.
   - Descrizione delle cartelle principali e dei file più importanti.

2. [Routing Dinamico](Routing-Dinamico)
   - Come funziona il routing dinamico (`app/[...slug]/page.tsx`).
   - Caricamento dei template in base al nome nel percorso URL.

3. [Configurazioni](Configurazioni)
   - File `config/templates.ts` (elenco dei template validi).
   - File `config/external-sites.ts` (siti esterni prodotti).
   - Configurazione dei colori e menu items nei template (`config.js`).

4. [Automazione con Plop](Automazione-con-Plop)
   - Generazione automatica di template, componenti e pagine.
   - Funzionamento dei generatori e scheletri dei file.

5. [Gestione dei Colori e Stili](Gestione-dei-Colori-e-Stili)
   - Variabili CSS dinamiche e integrazione con Tailwind CSS.
   - Ruolo del file `GlobalStyle.tsx`.

6. [Risorse Statiche](Risorse-Statiche)
   - Organizzazione delle risorse statiche nella cartella `public/`.
   - Accesso alle risorse tramite percorsi assoluti.

7. [Componenti](Componenti)
   - Architettura dei componenti (Atomi, Molecole, Organismi).
   - Componenti globali vs. locali.

8. [Personalizzazione e Scalabilità](Personalizzazione-e-Scalabilita)
   - Aggiunta di nuovi template.
   - Personalizzazione di un template esistente.

9. [Path Alias](Path-Alias)
   - Descrizione degli alias definiti nel progetto.
   - Linee guida per l'uso degli alias.

10. [Conclusione](Conclusione)
    - Riassunto delle scelte architetturali.
    - Suggerimenti per futuri sviluppi.

---

