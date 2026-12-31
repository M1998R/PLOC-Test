# Estrai Vino (PLOC Mini App)

Mini app per **PLOC** che filtra i vini attualmente in stock e ne estrae uno casuale da assaggiare.

## Funzionalità
- **Filtri preselettivi:** tipologia (`Tutti`, `Bianchi`, `Rossi`, `Rosati`, `Bollicine`), range annate, parola chiave (regione, vitigno, nome), solo preferiti.
- **Anti-ripetizione di sessione:** evita di ripescare subito la stessa bottiglia e si resetta automaticamente quando il pool è esaurito.
- **Apertura diretta:** apre la scheda del vino in PLOC tramite `sdk.ui.openWine(id)`.
- **Multilingua:** selettore `ITA / ENG / FRA / ESP` con salvataggio delle preferenze in `sdk.storage`.
- **Modalità demo:** se aperta fuori da PLOC mostra un catalogo di esempio.

## Permessi
- `read` (`sdk.cellar.wine.getAll()`, `sdk.storage.get/set()`, `sdk.ui.openWine()`). Nessuna modifica alla cantina.

## Installazione in PLOC
1. Apri il menu in PLOC → **Services > Mini-apps** → **Ajouter une mini-app**.
2. Incolla l'URL HTTPS della mini app (es. `https://m1998r.github.io/PLOC-Test/estrai-vino/` o, dopo il merge nella gallery ufficiale, `https://ploc-app.github.io/ploc-miniapps/estrai-vino/`).
