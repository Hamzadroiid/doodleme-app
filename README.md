<p align="center">
  <img src="captures/logo.png" alt="DoodleMe" width="280">
</p>

<p align="center">
  <strong>Tu l'imagines, Doudou le dessine, tu le colories.</strong><br>
  Une app de coloriage pour les 3–8 ans : l'enfant raconte une idée et reçoit un coloriage unique, créé pour lui.
</p>

<p align="center">
  iOS · Android · TypeScript · React · Capacitor · Node.js · IA générative
</p>

---

> Le code source est privé. Ce dépôt présente le projet : ce qu'il fait, comment il est construit et les choix techniques que j'ai faits.
> Statut : **version 1.0 acceptée par Apple, disponible sur l'App Store** (France, Belgique, Suisse, Luxembourg). Site : [doodleme.fr](https://doodleme.fr)

<p align="center">
  <img src="captures/1-atelier.png" width="200" alt="L'atelier de coloriage">
  <img src="captures/2-creer.png" width="200" alt="Créer un dessin à partir d'une idée">
  <img src="captures/3-coloriages.png" width="200" alt="Les coloriages offerts">
  <img src="captures/4-livre.png" width="200" alt="Le livre de l'enfant">
</p>

## L'idée

Les cahiers de coloriage proposent toujours les mêmes dessins. Avec DoodleMe, l'enfant dit (ou tape) ce qu'il a en tête, par exemple « un hérisson qui fait du ski ». Quelques secondes plus tard, il reçoit un vrai coloriage en noir et blanc, à colorier au doigt. Chaque dessin devient une page de **son propre livre**.

L'app est guidée par **Doudou**, une mascotte qui parle, encourage et explique quoi faire. Les plus petits n'ont donc pas besoin de savoir lire.

## Ce que fait l'app

- **Une idée → un coloriage** : saisie au clavier ou à la voix (reconnaissance vocale), dessin prêt en 10 à 20 secondes.
- **Un atelier de coloriage** pensé pour les petits doigts : pot de peinture, pinceau sensible à la pression du stylet, gomme, zoom, annuler / rétablir, palettes à thèmes et sauvegarde automatique.
- **Le livre de l'enfant** : couverture personnalisable, pages qu'on tourne, rubans « À colorier / En cours / Finie ».
- **Deux tranches d'âge** (3–5 et 6–8 ans) qui adaptent tout : la simplicité des dessins, l'épaisseur des traits, le nombre d'outils.
- **Plusieurs profils** sur un même appareil, pour les frères et sœurs.
- **Des coloriages offerts**, dessinés à la main, qui fonctionnent sans IA.

## Architecture

```
┌────────────────────────────┐        ┌──────────────────────────────────┐
│  App iOS / Android         │  HTTPS │  API Node.js (Express 5)         │
│  React 19 + Vite           │ ─────► │  SQLite (node:sqlite)            │
│  emballée avec Capacitor 8 │        │  file d'attente des générations  │
│  moteur de coloriage canvas│        │  bibliothèque de dessins commune │
└────────────────────────────┘        └───────────────┬──────────────────┘
                                                      │
                                      ┌───────────────▼──────────────────┐
                                      │  Cloudflare Workers AI           │
                                      │  FLUX.2 klein : le dessin        │
                                      │  Gemma 4 : comprendre / filtrer  │
                                      │  Whisper : la voix               │
                                      └──────────────────────────────────┘
```

| Partie | Technologies |
|---|---|
| App mobile | React 19, Vite, TypeScript, Capacitor 8 (iOS et Android), Web Worker, Canvas 2D |
| Serveur | Node.js 24 (TypeScript exécuté nativement), Express 5, SQLite intégré à Node, sharp |
| IA | Cloudflare Workers AI : FLUX.2 [klein] (image), Gemma 4 (texte), Whisper large v3 turbo (voix) |
| Hébergement | Render (API et site de présentation) |
| Tests | Tests intégrés à Node.js (`node:test`), parcours complets dans Chrome avec Playwright |

## Les défis techniques

### Un pot de peinture instantané, même sur un vieux téléphone
À l'ouverture d'un dessin, un **Web Worker** calcule une fois pour toutes la zone fermée de chaque pixel. Remplir une zone devient alors une simple recherche, sans algorithme de remplissage à chaque toucher. Les traits sont épaissis d'un pixel avant le calcul, pour que la couleur ne « fuie » pas par un petit trou du dessin. Ensuite, les zones sont prolongées sous les traits pour éviter les liserés blancs.

### Des contours toujours nets
Le dessin utilise **deux calques** : les couleurs en dessous et les contours transparents au-dessus, en plus haute résolution. Les traits noirs restent nets au zoom, et l'enfant ne peut pas les recouvrir. L'historique d'annulation ne garde que le rectangle modifié, avec un budget mémoire.

### Faire de l'IA un vrai coloriage
Un modèle d'image ne produit pas naturellement un coloriage pour enfant. Ma chaîne de traitement :
1. Gemma 4 comprend l'idée, même mal orthographiée ou dictée, et la traduit en consigne de dessin adaptée à l'âge.
2. FLUX.2 génère l'image.
3. Le serveur la **nettoie** : passage en noir et blanc pur, contours épaissis.
4. Un **contrôle qualité automatique** mesure la part de noir et d'aplats. Un dessin trop sombre ou ombré est relancé une fois avec une consigne plus stricte.

### Une bibliothèque commune pour diviser les coûts
Quand un enfant demande une idée déjà dessinée pour un autre enfant du même âge, le dessin existant est réutilisé, sans nouvel appel à l'IA. La demande est normalisée (accents, petits mots, « dessine-moi »…). La clé tient compte de l'âge, du style et de la version du modèle. Si trois enfants demandent la même chose en même temps, **une seule génération** est lancée, et les autres attendent son résultat. Un test automatique vérifie ce cas.

## Sécurité des enfants et vie privée

C'est le cœur du projet, pas une option :

- **Aucun compte à créer** : pas d'e-mail ni de vrai prénom, seulement un surnom et une tranche d'âge.
- **Contrôle parental** (un petit calcul) avant l'accord pour l'IA, le partage, l'impression et le signalement.
- **Triple filtrage des idées** : liste de mots (français et anglais, résistante aux accents, au l33t et aux lettres espacées), puis un modèle de langage, puis des consignes négatives au moment du dessin.
- **Pas de texte sur les dessins**, et pas de personnages protégés : une demande de personnage connu est transformée en personnage original.
- **Bouton « Signaler ce dessin »** : la page est retirée, et le dessin est bloqué pour tous les autres enfants.
- **Pas de publicité, pas de messagerie, pas de galerie publique**, aucun outil de mesure d'audience.
- Adresses IP jamais stockées en clair (HMAC), audio de la voix jamais conservé, polices hébergées localement, politique de sécurité du contenu (CSP) stricte.
- **Suppression de toutes les données** en un geste, depuis l'espace parents.

## Qualité

- **74 tests automatiques** : API, quotas, protection CSRF, filtrage, traduction, bibliothèque commune, connecteur IA testé contre un faux serveur, paiement.
- Parcours complets testés dans Chrome sur plusieurs tailles d'écran, avec captures automatiques.
- TypeScript strict de bout en bout.

## Au-delà de l'app

Pour faire connaître Doudou aux enfants, j'ai aussi publié un **livre de coloriage papier** avec la mascotte, imprimé à la demande sur Amazon (KDP) : [voir le livre sur Amazon](https://www.amazon.fr/dp/B0HTCSC2TL). Les enfants découvrent le personnage sur papier, puis le retrouvent dans l'app.

## Ce que ce projet m'a appris

- Mener une app **de l'idée jusqu'à l'App Store** : conception, développement, hébergement, captures, fiche, conformité aux règles d'Apple pour les apps destinées aux enfants, et échanges avec l'équipe de vérification.
- Intégrer de l'**IA générative en production**, avec ses vrais problèmes : la qualité, le coût, la sécurité et le temps de réponse.
- Optimiser du **rendu graphique** pour des appareils modestes.
- Penser **protection des mineurs et RGPD** dès la conception.

---

<p align="center">
  <img src="captures/site.png" width="720" alt="Le site de présentation de DoodleMe"><br>
  <sub>Le site de présentation : <a href="https://doodleme.fr">doodleme.fr</a></sub>
</p>

<p align="center">Conçu et développé par <strong>Hamza Sebiane</strong>.</p>
