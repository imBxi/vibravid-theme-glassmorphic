# Glassmorphic — tema per VibraVid

Tema "cristallo" per la GUI di VibraVid: sfondo con orbes sfumati, accento ciano
al posto del rosso di serie, pannelli traslucidi, tipografia Inter.

![anteprima](preview.jpg)

## Installazione

In VibraVid: **Impostazioni → Temi → Da GitHub**, incolla questo indirizzo:

```
https://github.com/imBxi/vibravid-theme-glassmorphic
```

Poi premi **Installa dal repository** e nella lista premi **Attiva**.

In alternativa scarica lo ZIP del repository (Code → Download ZIP) e trascinalo
sulla stessa scheda.

## Com'è fatto

```
theme.json    manifest (id, nome, versione, autore, css, preview)
theme.css     tutto il tema: 14 KB di CSS
preview.jpg   anteprima mostrata in Impostazioni → Temi
```

Niente template, niente Python: il tema viene caricato **dopo** il CSS
dell'applicazione e sovrascrive solo colori, sfondi, bordi, ombre e tipografia.
Per questo continua a funzionare dopo gli aggiornamenti di VibraVid.

## Personalizzarlo

La GUI espone la sua palette come variabili CSS. Le più utili:

| variabile | a cosa serve |
|---|---|
| `--cn-hot` | accento: link attivi, barre di avanzamento, focus, badge |
| `--cn-white` | testo principale |
| `--cn-mute` / `--cn-faint` | testo secondario e tenue |
| `--cn-void` / `--cn-deep` | sfondi |
| `--cn-surf` / `--cn-edge` | superfici e bordi |
| `--cn-go` / `--cn-gold` / `--cn-amber` | stati |

Cambiare accento:

```css
.cn { --cn-hot: #f97316; }
```

Sfondo, superfici e tipografia sono nelle prime sezioni di `theme.css`, ognuna
con un commento.

## Regole per non rompersi

1. Cambia **colori, raggi, ombre, font** — non dimensioni o posizioni dei
   contenitori: quelle sono la parte che upstream ristruttura.
2. Le immagini stanno in una cartella `assets/` accanto a `theme.css` e si
   richiamano con `url("assets/…")`.
3. `id` in `theme.json` deve essere minuscolo (`a-z 0-9 - _`) e diventare il nome
   della cartella: qui è `glassmorphic`.

## Licenza

MIT.
