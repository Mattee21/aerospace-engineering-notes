# Introduction to aerospace engineering – study notes

Illustrated, interactive study notes: flight basics and aerodynamics (four forces, airfoils and pressure, Bernoulli, drag), then flight dynamics (three axes, centre of gravity and stability, control surfaces, turning, angle of attack and stall).

The whole site is one page, `index.html`, plus the pictures and videos in `media/`.

## Come modificarlo

- **Dal sito di GitHub:** apri `index.html`, clicca sull'icona della matita, modifica e premi "Commit changes". Il sito si aggiorna da solo in circa un minuto.
- **Da VS Code:** clona il repository, modifica, poi fai commit e push.
- **Con Claude, in una chat nuova:** scrivi per esempio "Apri il repository Mattee21/aerospace-engineering-notes e aggiungi una sezione sulla propulsione". Claude collega il repository, modifica la pagina e pubblica le modifiche.

## Dove sono le cose nella pagina

- Il testo è HTML normale, sezione per sezione, nell'ordine in cui lo leggi.
- Le formule sono scritte tra `$$ ... $$` (LaTeX, mostrate con KaTeX).
- Le animazioni interattive sono nello script in fondo a `index.html`, una per blocco, con un commento che dice a quale figura appartengono (per esempio `/* ---------- Figure 9: drag bucket ---------- */`).
- Per aggiungere un video: mettilo in `media/` (MP4, H.264) e inseriscilo con un tag `<video>` come gli altri.

## Credits

Wingtip vortex photo: NASA Langley Research Center (public domain). Pitch, roll and yaw animations: NASA Glenn Research Center (public domain). Tail components: FAA Glider Flying Handbook (public domain). Airliner wing devices: Piotr Jaworski, CC BY-SA 2.5. Clips marked as AI-generated were made with Google Gemini and are illustrative, not real footage.
