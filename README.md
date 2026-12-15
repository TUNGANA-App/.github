# TuNgAnA

**La loi, accessible à tous, en français et en kirundi.**

TuNgAnA met les textes de loi dans la poche de chaque citoyen : une bibliothèque juridique claire, un assistant IA pour poser ses questions simplement, et un moyen de signaler une violation de la loi.

---

## Ce que nous construisons

- 📚 **Une bibliothèque juridique** : les textes de loi classés par domaine, puis par texte et par article, avec recherche et « loi du jour ».
- 🤖 **Un assistant juridique IA** qui répond aux questions en langage courant, en s'appuyant sur les textes.
- 📴 **La lecture hors ligne**, pour consulter les textes sans connexion.
- 🚨 **Le signalement de violations**, avec photos et option confidentielle, suivi depuis l'app.
- 🛠️ **Un portail d'administration** où les équipes des ministères publient, valident et mettent à jour les textes.

## Nos projets

| Dépôt | Description | Technologies |
|---|---|---|
| `tungana_app_mobile` | L'application mobile des citoyens | Flutter, Dart, Firebase Auth |
| `tungana_app_server` | L'API REST et le service IA | Node.js, Express, Sequelize, Python |
| `tungana_app_admin` | Le portail web d'administration | React, TypeScript, Vite, Tailwind CSS |

## Comment ça s'articule

```
App mobile (Flutter) ──┐
                       ├──► API Node.js ──► Service IA (Python)
Portail admin (React) ─┘         │
                                 └──► Base de données
```

Les applications parlent uniquement à l'API. Elles n'appellent jamais directement le service IA.

## Contribuer

1. Créez une branche à partir de `main`.
2. Faites des commits courts, avec un message qui dit ce qui change.
3. Ouvrez une pull request et demandez une relecture à un membre de l'équipe.
4. Ne commitez jamais de secrets (`.env`, clés Firebase, identifiants de base de données).

Chaque dépôt explique dans son propre README comment l'installer et le lancer.

---

<sub>Fait au Burundi, pour le Burundi</sub>.

*MuhireMax👩🏿‍💻*
