# Claude Model Router — 60s Tech

Pacchetto gratuito per usare in Claude Code il modello giusto per ogni compito: **Haiku** per cercare e fare lavori meccanici, **Sonnet** per costruire, **Opus** solo per decidere problemi difficili.

> Importante: una skill da sola **non cambia il modello della conversazione principale**. Questa skill insegna a Claude le regole di routing e gli fa delegare il lavoro a tre subagent già configurati con modelli diversi.

## Cosa contiene

- `.claude/skills/model-router/SKILL.md` — regole originali di scelta ed escalation.
- `.claude/agents/scout-haiku.md` — ricerca file, grep, log, triage e controlli meccanici con Haiku.
- `.claude/agents/builder-sonnet.md` — implementazione, bug fix, refactor e test con Sonnet.
- `.claude/agents/architect-opus.md` — architettura, debugging complesso e sicurezza con Opus.
- `settings.example.json` — esempio per impostare Sonnet come default dei subagent senza modello proprio.
- `LICENSE` — licenza MIT.

## Prima di iniziare

Ti servono:

1. Claude Code già installato e funzionante.
2. Un account Claude con accesso ai modelli che vuoi usare. Se Opus non è disponibile nel tuo piano, usa Sonnet anche per `architect-opus` oppure non installare quel subagent.
3. Un progetto di prova, meglio se con Git, così puoi vedere e annullare le modifiche.
4. Un backup di eventuali file `.claude/settings.json`, `.claude/agents/` e `.claude/skills/` già presenti. Non sovrascrivere alla cieca una configurazione che usi già.

## Installazione consigliata: solo in un progetto

Questa è la scelta più sicura per provare il pacchetto.

1. Scarica e decomprimi lo ZIP.
2. Apri la cartella del tuo progetto.
3. Copia la cartella `.claude` del pacchetto nella radice del progetto. Se `.claude` esiste già, copia dentro solo `skills/model-router` e i tre file in `agents/`, senza cancellare gli altri file.
4. Avvia Claude Code dalla cartella del progetto.
5. Chiedi: `Usa la skill model-router e dimmi quale subagent useresti per cercare dove viene gestito il login. Non modificare file.`
6. La risposta attesa è `scout-haiku`, perché è una ricerca a bassa ambiguità.

Esempio macOS/Linux, da adattare ai tuoi percorsi:

```bash
cp -R claude-model-router-60stech/.claude /percorso/del/tuo/progetto/
```

Esempio Windows PowerShell:

```powershell
Copy-Item -Recurse .\claude-model-router-60stech\.claude C:\percorso\del\tuo\progetto\
```

Se la cartella `.claude` esiste già, i comandi sopra possono unire o sovrascrivere file con lo stesso nome: fai prima il backup e controlla i nomi.

## Installazione per tutti i progetti

Solo dopo averlo provato in un progetto, puoi copiare `skills/model-router` e i tre agenti nella cartella personale `.claude` della tua home:

- macOS/Linux: `~/.claude/skills/` e `~/.claude/agents/`
- Windows: `%USERPROFILE%\.claude\skills\` e `%USERPROFILE%\.claude\agents\`

Non copiare `settings.example.json` sopra un `settings.json` esistente: aprilo, confronta le chiavi e unisci solo la parte `env` che ti serve.

## Default di sicurezza per i subagent

`settings.example.json` contiene:

```json
{
  "env": {
    "CLAUDE_CODE_SUBAGENT_MODEL": "sonnet"
  }
}
```

Serve a evitare che un subagent senza `model:` erediti Opus dalla conversazione principale. I tre subagent di questo pacchetto dichiarano già il proprio modello, quindi il default è una rete di sicurezza per gli altri.

## Come usarlo

Puoi lasciare decidere alla skill:

```text
Usa model-router: trova tutti i punti in cui leggiamo la variabile DATABASE_URL. Solo ricerca, nessuna modifica.
```

```text
Usa model-router: correggi il test che fallisce in tests/login.test.ts e riesegui solo quel test.
```

```text
Usa model-router: valuta se spostare le sessioni su Redis. Prima analisi e rischi, nessuna modifica.
```

Oppure puoi chiedere direttamente un subagent:

```text
Usa scout-haiku per cercare...
Usa builder-sonnet per implementare...
Usa architect-opus per analizzare...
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

## Sicurezza e privacy

- Il pacchetto contiene solo file Markdown e un esempio JSON: nessuno script, nessuna chiave, nessun invio di dati a servizi di 60s Tech.
- Leggi sempre skill e subagent prima di installarli: sono istruzioni che il tuo agente seguirà.
- I subagent inclusi limitano gli strumenti dichiarati, ma non sostituiscono permessi, revisione umana e Git.
- Non inserire segreti, password o dati personali nei prompt solo perché stai usando un modello più economico.

## Disinstallazione

Elimina dal progetto o dalla home:

- `.claude/skills/model-router/`
- `.claude/agents/scout-haiku.md`
- `.claude/agents/builder-sonnet.md`
- `.claude/agents/architect-opus.md`

Se avevi aggiunto `CLAUDE_CODE_SUBAGENT_MODEL` ai settings, rimuovi solo quella chiave.

## Fonti e ispirazione

Contenuti originali 60s Tech, basati sul comportamento documentato di Claude Code e su materiale pubblico citato nel video collegato. Verifica sempre la documentazione Anthropic aggiornata per nomi modello, limiti e prezzi del tuo piano.

## Installazione da GitHub

```bash
git clone https://github.com/60stech/claude-model-router.git
cp -R claude-model-router/.claude /percorso/del/tuo/progetto/
```

Se nel progetto esiste già `.claude`, copia solo `skills/model-router` e i tre file in `agents/`, dopo backup.
