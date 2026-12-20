# Gabarit ERJ 2026

Modèle utilisé pour la production des articles de l'European Rehabilitation Journal depuis 2026
(repris du projet Overleaf de Noray, vol. 6).

- `original/doc_org.cls` : classe commune à tous les types d'articles, sauf les éditoriaux.
  Trois marqueurs sont remplacés pour chaque article : `@@RECU@@` (date de réception),
  `@@ACCEPTE@@` (date d'acceptation) et `@@DOI@@` (`10.52057/erj.v<vol>i<num>.<id OJS>`).
- `original/styles/*.sty` : un style par type d'article, chargé par `\articletype{…}`.
  Le style ne change que le bandeau et la couleur : `org` (Original), `case` (Case report),
  `review`, `brief` (Brief report), `concept` (Concept – Viewpoint), `proto` (Protocol), `guide`, `edi`.
- `original/SFP-Logo.png` : logo de la première page.

Épreuves : option `lineno` de la classe, plus le filigrane « Accepted manuscript »
(`\AddToShipoutPicture`, à commenter pour la version finale).
