# Carrés logiques — entraînement (20 questions)

Test interactif **autonome** (un seul fichier HTML, sans serveur) consacré aux **carrés logiques**
(épreuve type « Master Mind » des concours). Méthodologie d'après *Tests psychotechniques*,
**B. Myers (Dunod)**.

---

## Contenu

**20 questions**, difficulté **facile → moyenne** (croissante) :

- **Facile** (4) — séquences de 2 cases, indices simples.
- **Facile +** (8) — séquences de 3 cases, indices simples.
- **Moyen** (8) — séquences de 3 cases, avec **indices mixtes** (« N bien placé(s) et M mal
  placé(s) ») et **bases de lettres** en plus des bases de chiffres.

Le test s'ouvre sur un **rappel de méthode** et un **exemple résolu** ; après chaque réponse, une
**explication détaillée** est affichée (rappel des chiffres écartés, rôle de l'indice mixte, etc.).

### Principe (rappel)
On cherche une séquence à partir d'un carré et d'indices comparant chaque rangée à la solution :
*aucun élément commun* / *bien placé(s)* (bonne position) / *mal placé(s)* (présent mais ailleurs)
/ *mixte* (N bien placés **et** M mal placés). La solution est toujours **unique**.

---

## Fiabilité (vérifié par programme)

Chaque carré est contrôlé par un **solveur exhaustif** : **solution unique** garantie, et
**chacune des 3 mauvaises réponses enfreint au moins un indice**. La **distribution des bonnes
réponses** est **tirée au hasard** (différente à chaque génération), équilibrée et sans schéma
prévisible (jamais 3 positions identiques d'affilée).

---

## Remontée des résultats

À la fin, le bouton **« Envoyer mes résultats au formateur »** ouvre la messagerie de l'apprenant
avec un e-mail pré-rempli (score global) adressé à :

```
r.fabbri@fjt-tarbes.fr
```

Envoi par `mailto:` — aucune donnée stockée ni transmise sans action de l'apprenant.

---

## Mettre en ligne sur GitHub Pages

1. Déposer **`index.html`** (garder ce nom) et `README.md` dans un dépôt.
2. **Settings → Pages** ; *Source* : **Deploy from a branch** ; *Branch* : **main**, dossier **/ (root)**.
3. Après ~1 minute : `https://<compte>.github.io/<dépôt>/`. Partager le lien (PC, tablette, mobile).

---

## Personnalisation

- **Adresse de réception** : dans `index.html`, chercher `var EMAIL =` et remplacer l'adresse.
- **Régénérer** : `build.py` reconstruit le test ; à chaque exécution, 20 nouveaux carrés sont
  tirés et **re-vérifiés** (solution unique), et la distribution des réponses est **re-mélangée**.

## Fichiers
- `index.html` — le test (à déposer sur GitHub Pages)
- `README.md` — ce fichier
- `build.py` — générateur (solveur + vérifications + rendu)
