# CLAUDE.md — Gestione Condominio (ripartizione bollette acqua e luce)

## Architettura della repository

Il pacchetto si chiama `gestione-condominio-acqua` ed è alla versione 1.0.0. Oggi è una SPA React che gira solo nel browser: non ha backend né chiamate di rete e salva lo stato in `localStorage`.

**Lavoro in corso:** trasformare l'app in un'applicazione desktop Electron e dismettere la versione web. I dati vanno salvati in SQLite al posto di `localStorage`. I dati già presenti in `localStorage` non vanno recuperati.

Struttura attuale:

```text
index.html                 # entry Vite; icona "/vite.svg" con path assoluto, titolo "Conteggio acqua condominio"
vite.config.ts             # plugin react + tailwindcss, alias "@", manualChunks per pacchetto, blocco `test` (duplicato)
vitest.config.ts           # config test effettiva: include, coverage.include, soglie 70%, reporter json-summary
tsconfig.json              # solo references → tsconfig.app.json (src) e tsconfig.node.json (solo vite.config.ts)
biome.json                 # lint + format
public/vite.svg
.github/workflows/pullrequest.yml, code-duplication.yml
.github/copilot-instructions.md, copilot-commit-message-instructions.md
src/
  main.tsx                 # createRoot(#root) + StrictMode + <App/>
  App.tsx                  # header (Home/Storico/Reset), tab Acqua/Luce, Stepper, rendering condizionale degli step
  store/useAppStore.ts     # unico store Zustand con persist (localStorage)
  types/index.ts           # tipi di dominio + APP_STEPS
  utils/calcoli.ts         # calcoli di ripartizione (getConsumoReale, fmt, fmtEur, …)
  utils/esporta.ts         # export PDF (modern-screenshot + jsPDF) e CSV (Blob + <a download>)
  utils/cn.ts, utils/index.ts
  components/*Step.tsx     # CondominiStep, BollettaStep, BollettaLuceStep, ConsumiStep, RisultatiStep, StoricoStep
  components/ui/           # Alert, Badge, Button, Card, Input, Modal, NumberInput, Select, Separator, Stepper, Tooltip (+ index.ts)
  test/setup.ts            # jest-dom + mock di HTMLAnchorElement.click per blob/download
  __tests__/*.test.ts(x)
```

Flusso dell'interfaccia (da `App.tsx`):
- `type` (`'acqua' | 'luce'`) decide la tab attiva.
- `activeStep` (`condomini | bolletta | consumi | risultati | storico`) decide quale componente viene mostrato.
- Lo step `bolletta` mostra `BollettaStep` per l'acqua e `BollettaLuceStep` per la luce.
- `ConsumiStep` compare solo con l'acqua.
- Con lo step `storico` attivo, tab e Stepper sono nascosti.
- `completedSteps` viene calcolato in `App` a partire da condomini, bolletta e consumi.

Store (`useAppStore.ts`):
- **Stato:** `condominiAcqua`, `condominiLuce`, `bolletta`, `bollettaLuce`, `type`, `activeStep`, `storico`.
- **Persistenza:** `persist` con `name: 'condominio-acqua-v4'`, `version: 4` e una `migrate` per le versioni < 3 e < 4.
- **Azioni sui condomini:** `addCondomino`, `updateCondomino`, `deleteCondomino` e `setCondomini` lavorano sulla lista che corrisponde a `state.type`.
- **Valori predefiniti:** `BOLLETTA_DEFAULT` e `BOLLETTA_LUCE_DEFAULT` vengono calcolati quando il modulo viene caricato: oggi e 3 mesi fa.

Architettura Electron prevista. È solo una proposta del sopralluogo: nessuno di questi file esiste ancora.
- **Processo main:** apre il DB SQLite in `app.getPath('userData')`.
- **Preload:** usa `contextBridge` ed espone un'API ristretta e tipizzata (`window.api.*`).
- **Renderer:** l'attuale `src/`, con `contextIsolation: true`, `nodeIntegration: false` e `sandbox: true`.
- **Cartella prevista:** `electron/`, con main, preload, schema DB, repository e handler IPC.
- **Schema consigliato:**
  - `condomini`, con colonna `tipo_bolletta`;
  - `bolletta_corrente`, con una riga per tipo;
  - `storico`, con chiave primaria `${tipo}-${numeroBolletta}`; le colonne `bolletta` e `condomini` restano in JSON.
- **Cosa non salvare nel DB:** `type` e `activeStep` sono stato della UI. Al massimo possono andare in una tabella `settings`.

## Stack tecnologico

Versioni dichiarate in `package.json`:

| Ambito | Tecnologie |
|---|---|
| Linguaggio | TypeScript ^6.0.3, ESM (`"type": "module"`) |
| UI | React e React DOM ^19.2.6 |
| Build | Vite ^8.0.13. Il README dice "Vite 6" ed è da correggere. Plugin: `@vitejs/plugin-react` ^6.0.2, `@tailwindcss/vite` ^4.3.0. `vite-tsconfig-paths` ^6.1.1 è installato ma non compare in `vite.config.ts` |
| Stato | Zustand ^5.0.13 con `persist` |
| Stile | Tailwind CSS ^4.3.0, `tailwind-variants` ^3.2.2, `tailwind-merge` ^3.6.0, `clsx` ^2.1.1 |
| Icone | `iconoir-react` ^7.11.0 |
| Export | `modern-screenshot` ^4.7.0 e `jspdf` ^4.2.1; il CSV è scritto a mano con separatore `;` e BOM UTF-8 |
| Test | Vitest ^4.1.6, `@vitest/coverage-v8`, jsdom ^29.1.1, Testing Library (react, jest-dom, user-event) |
| Lint e format | Biome ^2.4.15 |
| Package manager | pnpm 10.33.0, fissato in `packageManager`. In `pnpm.peerDependencyRules` è ammesso TypeScript 6 per `vite-tsconfig-paths>tsconfck` |
| CI | GitHub Actions su `ubuntu-latest` con Node 24 |

Cose ancora da decidere:
- **Electron, tool di build e packaging:** non ancora presenti. Il sopralluogo suggerisce `electron-vite` oppure `vite-plugin-electron`, più `electron-builder` con target Windows.
- **Driver SQLite:**
  - `better-sqlite3`: modulo nativo, va ricompilato per Electron;
  - `node:sqlite`: non richiede compilazione, ma è sperimentale e serve Node ≥ 22.5 dentro Electron.
- **`.npmrc`:** non ne ho letto il contenuto. Il sopralluogo riporta `shamefully-hoist=true`.

## Comandi CLI

Comandi attuali da `package.json`:

| Comando | Esegue |
|---|---|
| `pnpm install` | installazione |
| `pnpm dev` | `vite --host --port 3000`; va rimosso o sostituito con l'avvio di Electron |
| `pnpm build` | `tsc -b && vite build` |
| `pnpm preview` | `vite preview`; va rimosso con la dismissione della web app |
| `pnpm lint` | `biome lint ./src` |
| `pnpm format` | `biome format --write ./src` |
| `pnpm check` | `biome check ./src` |
| `pnpm test` | `vitest run` |
| `pnpm test:coverage` | `vitest run --coverage` |
| `pnpm typecheck` | `tsc --noEmit` |

Passi della CI (`pullrequest.yml`), in ordine:
1. `pnpm install`
2. `pnpm check`
3. `pnpm tsc --noEmit`
4. `pnpm build`
5. `pnpm test:coverage`
6. Commento sulla PR, generato da `coverage/coverage-summary.json` con soglia 70.
7. Upload di `coverage/` come artefatto.

Non conosco il contenuto di `code-duplication.yml`.

Non esistono ancora comandi per avviare Electron in sviluppo, fare la build di main e preload o creare il pacchetto dell'app: vanno aggiunti.

## Punti critici

**Persistenza e store**
- Tutta la persistenza passa da `useAppStore.ts`. Nessun componente usa `localStorage` direttamente.
- Visto che i vecchi dati non vanno recuperati, si possono eliminare `persist`, `name`, `version` e `migrate`.
- **Idratazione asincrona.** Con IPC il caricamento diventa asincrono:
  - al primo render la UI mostra i valori di default;
  - una scrittura fatta prima del caricamento può sovrascrivere il DB con stato vuoto.
  Serve un gate: caricare i dati prima di `createRoot` in `main.tsx`, oppure usare un flag `hasHydrated`.
- **Scritture frequenti.** `setBolletta` e `updateCondomino` partono a ogni modifica dei campi, quindi servono debounce o una coda di scrittura serializzata. `importaDati` e il reset vanno eseguiti in transazione.
- **Semantica da non cambiare:**
  - `reset()` **non** svuota lo storico (lo fa `svuotaStorico`) e reimposta `type='acqua'` e `activeStep='condomini'`. I test si basano su questo comportamento.
  - `salvaInStorico` esce subito se `numeroBolletta` è vuoto. Fa un upsert sull'id `${type}-${numero}` e mantiene la `dataInserimento` originale. I nuovi elementi vengono messi in testa alla lista.
  - `caricaDaStorico` imposta `type` e la bolletta e i condomini del tipo, poi porta a `activeStep='risultati'`. Se l'id non esiste non fa nulla.
  - `setType` riporta anche `activeStep` a `'condomini'`.
- **`importaDati`** fa uno spread di un JSON qualsiasi nello stato, senza validarlo. Con SQLite un file malformato verrebbe salvato in modo permanente, quindi servono validazione e transazione.
- **Formato di export instabile.** `handleExport` in `StoricoStep` serializza l'intero stato (compresi `type`, `activeStep` e le funzioni, che vengono scartate): va definito un formato di backup stabile.
- **Blocco dello storico.** `isLocked` (più di 7 giorni) è calcolato solo nella UI. Il campo `locked` viene sempre salvato a `false` e non viene mai letto.

**Electron**
- **Script di install bloccati.** pnpm 10 blocca gli script di install per default. Bisogna aggiungere `pnpm.onlyBuiltDependencies` per `electron` e per l'eventuale `better-sqlite3`, altrimenti l'app non parte.
- **ESM e preload.** Il progetto è `"type": "module"`. Con `sandbox: true` il preload deve essere CommonJS (`.cjs`). Il main in ESM richiede Electron ≥ 28.
- **Caricamento da `file://`.** Serve `base: './'` in Vite. L'icona `/vite.svg` in `index.html` ha un path assoluto e non si carica. `crypto.randomUUID` (usato in `addCondomino`) richiede un contesto sicuro.
- **`confirm()` e `alert()`** sono usati in `App.tsx` (reset) e in `StoricoStep.tsx` (import ed eliminazione). In Electron su Windows, dopo un dialog sincrono gli input possono perdere il focus. Vanno sostituiti con il `Modal` esistente oppure con `dialog.showMessageBox` via IPC.
- **Sicurezza:**
  - il renderer non deve accedere a `ipcRenderer` grezzo né a SQL arbitrario;
  - va impostata una CSP in `index.html`;
  - vanno bloccati la navigazione esterna e `window.open`.
- **Download dei file.** Gli export CSV, PDF e JSON scaricano tramite `<a download>`. In Electron conviene usare `dialog.showSaveDialog`.

**Test, typecheck e CI**
- **Due config di test.** Vitest usa `vitest.config.ts`, che ha la precedenza. È l'unica config con il reporter `json-summary` che serve alla CI. Il blocco `test` dentro `vite.config.ts` è un duplicato con differenze: se si tocca `vite.config.ts` per Electron, bisogna fare attenzione a quale config resta attiva.
- **Coverage parziale.** `coverage.include` elenca i file uno per uno. `StoricoStep.tsx`, `App.tsx`, `main.tsx`, `Tooltip.tsx` e il futuro codice Electron sono esclusi. Il repository SQLite va testato a parte, per esempio con un DB in memoria.
- **Test dello store.** `store.test.ts` presuppone azioni sincrone e un `localStorage` jsdom. Con l'IPC bisogna mettere un mock di `window.api` in `src/test/setup.ts`.
- **Typecheck che forse non controlla nulla.** `tsconfig.json` ha `files: []`, quindi `tsc --noEmit` (usato da `pnpm typecheck` e dalla CI) probabilmente non controlla nulla. Il controllo vero avviene con `tsc -b` dentro `pnpm build`.
- **Gate di qualità limitati a `./src`.** Biome lavora solo su `./src` e `tsconfig.node.json` include solo `vite.config.ts`. Una nuova cartella `electron/` va aggiunta a Biome, ai tsconfig (lib Node, niente DOM) e ai tipi globali di `window.api`.
- **CI solo su Ubuntu.** Il packaging per Windows e la ricompilazione nativa richiedono un job dedicato.

**Altro emerso dai file**
- `exportToPDF` e `generatePDFBlobUrl` sono quasi identici: il codice è duplicato.
- `exportToPDF` salva sempre come `ripartizione-acqua-${dataScadenza}.pdf`, anche per la bolletta luce.
- `.gitignore` non copre l'output di Electron (`out/`, `release/`) né eventuali file `.db`.
- README, `copilot-instructions.md` (che parla di "modern web application") e `CONTEXT.md` descrivono ancora la web app e `localStorage`: vanno aggiornati.

**Informazioni mancanti:** non ho il contenuto di `.npmrc`, `code-duplication.yml`, `copilot-commit-message-instructions.md`, `calcoli.ts`, dei componenti step e UI diversi da `StoricoStep`, di `Stepper` e degli altri test.

## Convenzioni di codice e best practice

**Formato (Biome)**
- Indentazione con tab, apici singoli, punto e virgola solo dove serve (`asNeeded`), fine riga LF.
- `organizeImports` attivo e `useSortedClasses` in warning (classi Tailwind ordinate).
- Regole disattivate: `noExplicitAny`, `noArrayIndexKey`, `noNonNullAssertion`, `noDangerouslySetInnerHtml`, `noImportantStyles`, `noImgElement`.

**TypeScript**
- `strict`, `noUnusedLocals`, `noUnusedParameters`, `verbatimModuleSyntax` (usare `import type`), `erasableSyntaxOnly` (niente enum né parameter properties), `noUncheckedSideEffectImports`.
- Alias `@/*` → `src/*`.

**Organizzazione del codice**
- Componenti con export nominati (`export function App`), esportati tramite barrel (`components/index.ts`, `components/ui/index.ts`, `utils/index.ts`).
- Nomi di dominio in italiano (`condomini`, `bolletta`, `storico`, `salvaInStorico`, `calcoli`, `esporta`). Commenti misti italiano e inglese.
- Stili solo con classi Tailwind. Le varianti si fanno con `tailwind-variants` e le classi si uniscono con `cn` (`utils/cn.ts`).
- La logica di calcolo resta in `utils/calcoli.ts`, come funzioni pure da riusare nel renderer senza modifiche.

**Test**
- I test stanno in `src/__tests__/` con suffisso `*.test.ts` o `*.test.tsx`, in ambiente jsdom con `globals: true`.
- Le modifiche allo store si fanno dentro `act()`.
- La soglia minima di coverage è 70% su statements, branches, functions e lines, e la CI la applica. Ogni file nuovo che deve contare va aggiunto a `coverage.include` in `vitest.config.ts`.

**Review e commit**
- Le istruzioni Copilot chiedono di evitare `any` e cast non sicuri (in contrasto con la regola Biome disattivata), di gestire gli errori nelle operazioni asincrone, di validare i dati esterni e di curare l'accessibilità (HTML semantico, label, navigazione da tastiera).
- Il commento della review va scritto in italiano, diviso in **Miglioramenti**, **Problemi** e **Refactor consigliati**.
- Le regole per i messaggi di commit sono in `.github/copilot-commit-message-instructions.md`, che non ho letto.

**Per la migrazione a Electron**
- Lo store Zustand resta la fonte di verità per la UI. Le azioni chiamano il repository via `window.api` e il renderer non vede mai l'SQL.
- I contratti IPC si tipizzano partendo dai tipi in `src/types/index.ts`.
- Lint, typecheck e test vanno estesi a `electron/` prima di considerare chiuso il lavoro.
