# 🦁 Gestion d'un zoo — Java

> Projet de **programmation orientée objet en Java** réalisé en BTS SIO.

![Java](https://img.shields.io/badge/Java-POO-ED8B00?logo=openjdk&logoColor=white)

Application console qui simule la gestion d'un zoo : animaux, enclos, personnel et visiteurs.

## ✨ Ce que le projet montre

- **Héritage** : une classe `Animaux` abstraite, déclinée en `Lion`, `Oiseau` et `Serpent`, et une classe `Personnel` déclinée en `Soigneur`
- **Polymorphisme** : chaque animal a ses propres comportements
- **Encapsulation** : chaque entité gère ses propres données
- **Deux modes** : gestion du zoo (`GererZoo`) et visite du zoo (`visiterZoo`)

## 🏗️ Structure

```
src/
├── Entite/   # Animaux, Lion, Oiseau, Serpent, Enclos, Personnel, Soigneur, Visiteur
└── Zoo/      # Main, GestionZoo, GererZoo, visiterZoo
```

## 🚀 Lancer le projet

Ouvrir le dossier dans IntelliJ IDEA et exécuter `src/Zoo/Main.java`.

Ou en ligne de commande :

```bash
javac -d out src/Entite/*.java src/Zoo/*.java
java -cp out Zoo.Main
```

---

👤 **Mathis Semery**, Bachelor Architecture Logicielle à l'ESGI
