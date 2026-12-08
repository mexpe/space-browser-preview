# Space Browser Preview

Questo repository pubblica la preview sperimentale di `mexpe/space-browser` su GitHub Pages. Il codice dell’applicazione si sviluppa in `space-browser`, normalmente sul ramo `dev/artificial-life`. La CI usa Node.js 24, installa le dipendenze dal lockfile, compila ed esegue le regressioni prima di pubblicare.

## Aggiornare la preview

1. In `mexpe/space-browser`, esegui `npm ci`, `npm run build -- --base=./` e `npm test`. Rendi disponibile su GitHub il commit dell’applicazione da pubblicare.
2. In [preview.yml](.github/workflows/preview.yml), aggiorna `ref` nello step che scarica `mexpe/space-browser` con lo SHA completo di quel commit.
3. Quando la modifica arriva su `main` di questo repository, GitHub Actions avvia il deploy. È disponibile anche l’avvio manuale di **Deploy experimental preview**. Controlla nel riepilogo della run il commit realmente compilato e nel job di deploy l’URL di Pages.
4. Verifica che la home apra l’esploratore. Quando il commit pubblicato include i collegamenti a Genesis, verifica che si raggiunga l’osservatorio dalla home, che **Passo** incrementi il ciclo e che funzioni il collegamento di ritorno.

L’artefatto usa `experimental.html` anche come `index.html`. Il workflow rimuove la copia di `data/jordaan.json` dall’artefatto dopo i test. La fixture geografica rimane disponibile nel checkout dell’applicazione.

## Riprendere il lavoro con ChatGPT o Codex

Per cambiare l’applicazione apri il repository `mexpe/space-browser` e fai leggere `AGENTS.md` e `docs/ambiente-e-sviluppo.md`. Apri questo repository quando devi cambiare il deploy o la versione pubblicata. Nel resoconto indica separatamente il commit dell’applicazione, la modifica al workflow e l’eventuale esito della pubblicazione.
