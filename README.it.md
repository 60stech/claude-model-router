# Claude Model Router — 60s Tech

[English](README.md) | **Italiano**

Plugin gratuito per Claude Code per usare il modello giusto per ogni compito: **Haiku** per cercare e fare lavori meccanici, **Sonnet** per costruire, **Opus** solo per decidere problemi difficili.

> Importante: una skill da sola **non cambia il modello della conversazione principale**. Il routing funziona delegando a tre subagent che dichiarano il proprio `model:`.

## Installazione con un unico comando

Serve Claude Code **v2.1.292 o successiva** per la forma in un comando:

```bash
claude plugin install claude-model-router --marketplace 60stech/claude-model-router
```

Versioni precedenti di Claude Code: aggiungi il marketplace una volta, poi installa con l'id del plugin:

```bash
claude plugin marketplace add 60stech/claude-model-router
claude plugin install claude-model-router@60stech
```

Poi avvia Claude Code e fai un test in sola lettura:

```text
/claude-model-router:model-router trova dove viene gestito il login. Solo ricerca, non modificare file.
```

Atteso: il lavoro viene delegato allo scout Haiku (`claude-model-router:scout-haiku`), perché è una ricerca a bassa ambiguità.

Aggiornamento successivo:

```bash
claude plugin update claude-model-router@60stech
```

## Alternativa: solo skill con npx skills

Se vuoi solo le regole di routing come skill, senza i tre subagent:

```bash
npx skills add 60stech/claude-model-router --skill model-router -a claude-code
```

Nota: la skill da sola non può cambiare modello. Senza gli agenti del plugin, Claude può solo applicare le regole ai subagent che hai già. L'installazione plugin qui sopra è la configurazione completa.

## Cosa contiene

```text
.claude-plugin/plugin.json        manifest del plugin (nome, versione 0.2.0)
.claude-plugin/marketplace.json   catalogo marketplace che elenca questo plugin
skills/model-router/SKILL.md      regole di routing ed escalation
agents/scout-haiku.md             Haiku, effort low, sola lettura (Read/Glob/Grep)
agents/builder-sonnet.md          Sonnet, effort medium, implementazione e test
agents/architect-opus.md          Opus, effort high, architettura/sicurezza/debugging difficile
settings.example.json             default di sicurezza opzionale per altri subagent
LICENSE                           MIT
```

Nessuno script, nessun hook, nessun server MCP, nessuna chiamata di rete: solo istruzioni Markdown e manifest JSON.

## Verifica l'affidabilità di una skill/plugin prima di installarla

Una skill o un plugin non è solo documentazione: sono istruzioni che il tuo agente seguirà, e alcuni pacchetti includono anche script, hook o permessi ampi sugli strumenti. Prima di installare questo plugin — o qualsiasi altro — segui questa checklist:

1. **Leggi prima tutti i file.** Apri i manifest, `SKILL.md` e ogni file agente. Qui è tutto Markdown più JSON: nessuno script eseguibile, nessun installer, nessun hook, nessun server MCP.
2. **Controlla gli strumenti dichiarati.** `scout-haiku` è in sola lettura (Read/Glob/Grep), `builder-sonnet` può modificare ed eseguire test (Edit/Write/Bash), `architect-opus` può usare Bash per l'analisi. Se un pacchetto chiede strumenti più ampi di quelli che servono al suo compito, non installarlo finché non capisci perché. Ricorda che Bash è potente: approva i comandi uno per uno finché non ti fidi del comportamento nel tuo progetto.
3. **Cerca i segnali d'allarme.** Nei file cerca: richieste di chiavi API, password o token; istruzioni per inviare codice o dati a servizi esterni; comandi che scaricano ed eseguono; istruzioni per disattivare permessi, ignorare regole di sicurezza o nasconderti azioni; testo offuscato o codificato che non riesci a leggere. Ognuno di questi è un motivo per fermarsi e chiedere, non per installare.
4. **Controlla la fonte.** Preferisci un repository pubblico ispezionabile: chi lo pubblica, storia dei commit, release, licenza. Questo plugin è pubblicato su https://github.com/60stech/claude-model-router con licenza MIT; fissa una release/tag quando vuoi una versione stabile invece dell'ultimo commit.
5. **Installa prima in un progetto di prova**, meglio se con Git, e fai il backup di eventuali configurazioni `.claude` esistenti. Non unire mai i settings alla cieca.
6. **Fai prima un test in sola lettura** (qui sopra) e verifica che nessun file cambi. Poi prova un compito piccolo e controlla il diff Git prima di accettare qualsiasi modifica.
7. **Mantieni la revisione umana.** I limiti sugli strumenti riducono il rischio ma non sostituiscono i permessi di Claude Code, Git e il tuo controllo. Non incollare segreti o dati personali nei prompt solo perché li gestisce un modello più economico.

Se in una skill/plugin qualcosa non si riesce a spiegare in parole semplici — cosa fa, quali strumenti le servono, dove vanno i dati — trattala come non affidabile e non installarla.

## Default di sicurezza per altri subagent

I tre agenti del plugin dichiarano il proprio modello. Per qualsiasi altro subagent senza riga `model:`, unisci questo ai settings di Claude Code così non eredita Opus dalla conversazione principale (vedi `settings.example.json`):

```json
{
  "env": {
    "CLAUDE_CODE_SUBAGENT_MODEL": "sonnet"
  }
}
```

Non sovrascrivere un `settings.json` esistente: confronta le chiavi e unisci solo la parte `env` che ti serve.

## Come usarlo

Lascia decidere alla skill:

```text
Usa model-router: trova tutti i punti in cui leggiamo la variabile DATABASE_URL. Solo ricerca, nessuna modifica.
```

```text
Usa model-router: correggi il test che fallisce in tests/login.test.ts e riesegui solo quel test.
```

```text
Usa model-router: valuta se spostare le sessioni su Redis. Prima analisi e rischi, nessuna modifica.
```

Oppure chiedi direttamente un agente:

```text
Usa claude-model-router:scout-haiku per cercare...
Usa claude-model-router:builder-sonnet per implementare...
Usa claude-model-router:architect-opus per analizzare...
```

## Regola pratica

| Compito | Modello | Esempi |
|---|---|---|
| Cercare, elencare, classificare | Haiku | grep, log, rinomine, formattazione, triage |
| Costruire e correggere | Sonnet | feature standard, bug fix, refactor, test, review normale |
| Decidere problemi difficili | Opus | architettura, sicurezza, debugging con molte ipotesi, scelte irreversibili |

Parti basso e sali solo se serve: Haiku debole o bloccato → Sonnet; Sonnet bloccato o rischio alto → Opus con contesto già ristretto.

Mai Haiku per security audit o decisioni architetturali. Mai Opus per rinominare variabili o cercare un file.

## Risparmio: caveat onesto

Con un mix ipotetico di 40% compiti semplici, 45% medi e 15% complessi, alcune skill di routing stimano circa il 59% di costo in meno rispetto a usare sempre il modello più forte. Non è una promessa: il risultato dipende dal tuo mix reale, dai prezzi/limiti del piano, dalla lunghezza del contesto e dal **rework**, cioè dal lavoro da rifare se un modello economico sbaglia.

## Disinstallazione

```bash
claude plugin uninstall claude-model-router@60stech
```

Se avevi aggiunto `CLAUDE_CODE_SUBAGENT_MODEL` ai settings, rimuovi solo quella chiave. Se hai installato la variante solo skill con `npx skills`, rimuovila con `npx skills remove model-router`.

## Fonti

Contenuti originali 60s Tech, basati sul comportamento documentato dei plugin Claude Code (https://code.claude.com/docs/en/plugins/publish). Verifica sempre la documentazione Anthropic aggiornata per nomi modello, limiti e prezzi del tuo piano.
