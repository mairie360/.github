# 🔍 *Processus de revue de code : Garantir la qualité avant l’intégration*

Un processus de **revue de code** structuré permet d’assurer la qualité, la maintenabilité et la cohérence du code avant son intégration dans la branche principale.

---

## 🚀 1. **Soumettre une Pull Request (PR)**  

Lorsqu’une fonctionnalité est terminée, le développeur soumet une **Pull Request (PR)** pour relecture.

✅ **Étapes à suivre :**  
- Pousser la branche sur le dépôt.
- Ouvrir une PR vers la branche `main`.   
- Ajouter une **clear description** résumant:  
  - Le problème résolu. 
  - L’approche ou la solution mise en place.  
  - Les impacts potentiels ou dépendances.  
- Lier la PR à une **issue correspondante** (si applicable).  

---

## 📋 2. **Vérifications automatiques avant la revue**  

Avant toute revue manuelle, les tests et contrôles automatiques doivent réussir afin de garantir une base de qualité minimale.

Attendre la validation de ces vérifications avant de demander une relecture.

---

## 🧐 3. **Analyse du code : qualité et bonnes pratiques**  

Le relecteur examine le code en portant attention à sa qualité, sa lisibilité et sa conformité aux bonnes pratiques.

### **Points à vérifier lors d’une revue:**  
🔹 **Clarté du code**: le code est-il facile à comprendre ? Les noms de variables et fonctions sont-ils explicites ?
🔹 **Bonnes pratiques**: le code respecte-t-il les principes SOLID, DRY, KISS ?
🔹 **Efficacité**: y a-t-il des boucles inutiles, calculs redondants ou logiques trop complexes ?
🔹 **Sécurité**: existe-t-il des failles potentielles (injection SQL, XSS, mots de passe en dur, etc.) ?
🔹 **Tests**: les tests couvrent-ils les cas limites et les comportements attendus ?  
🔹 **Documentation**: les fonctions et classes sont-elles correctement documentées ? 

✅ **Étapes à suivre :**  
- Laisser des **constructive comments** et des suggestions.  
- **Approuver ou demander** des modifications selon la qualité du code. 
- **Signaler** toute anomalie critique à corriger avant l’intégration.

---

## 🔄 4. **Demander des modifications et itérer**  

Si des corrections sont nécessaires, le développeur doit mettre à jour la PR en conséquence.

✅ **Étapes à suivre :**  
- Corriger tous les points demandés. 
- Pousser les mises à jour sur la même branche (la PR se met à jour automatiquement).  
- Répondre aux commentaires pour clarifier les choix effectués. 
- Relancer les **tests** et **linters** après chaque modification. 

---

## ✅ 5. **Approbation et fusion de la PR**  

Une fois toutes les remarques traitées, le relecteur peut approuver la PR et l’autoriser à être fusionnée dans la branche principale.  

---

## 🎯 Conclusion  

Un processus de **revue de code** bien structuré garantit un code de haute qualité, maintenable et sécurisé.
En suivant ces étapes, les équipes peuvent **collaborer efficacement** et **livrer des fonctionnalités fiables** en toute confiance.

✨ **Une bonne revue de code, c’est du meilleur code et une équipe plus forte !** 🚀  

---

## ⚙️ 6. **PRs mécaniques : sans ticket, sans relecteur** (MAIR-1248)

Une **PR mécanique** ne fait que :
- monter une version (dépendance, lib interne, image, pin de `mairie360/CICD`) ;
- régénérer un contrat (`contracts/openapi.json` d'un front après la montée de son package `*-openapi`) ;
- rafraîchir un lockfile (`package-lock.json`, `Cargo.lock`…).

Elle n'a besoin **ni de ticket Jira, ni d'issue, ni d'item Project, ni de relecteur**, et la section
« Personal data » du modèle de PR peut être retirée. La classe est décidée **par le diff**, jamais par
le titre ou un label : le check RGPD de `mairie360/CICD` (`tests/gdpr/pr/mechanical.mjs`) la reconnaît
et la laisse passer ; toute autre modification (code, tests, docs, nouvelle dépendance) rend la PR
fonctionnelle, et une PR fonctionnelle sans section RGPD reste bloquée.

Les PRs Renovate des libs et images internes sont mergées seules une fois la CI verte (MAIR-1247) ;
les autres PRs mécaniques sont mergées dès que la CI est verte, sans attendre de revue.

---

## 🎫 7. **Valider un ticket, pas chaque PR** (MAIR-1248)

Un ticket fonctionnel touche souvent plusieurs dépôts (API, BFF, front, Deploiment). La **validation
humaine se fait une fois, sur l'ensemble de ses PRs** :
- chaque PR du ticket liste les autres dans sa description (« Other PRs of the ticket ») ;
- le relecteur relit le ticket de bout en bout (toutes les PRs) et approuve chacune dans la même passe ;
- les PRs sont mergées dans l'ordre des couches (API → BFF → front), chacune avec sa CI verte ; pendant
  le développement, la PR consommatrice peut pointer sur la préversion du contrat de la PR productrice
  (`0.0.0-pr-<n>-<sha>`, MAIR-1244), remplacée par la version `dev` avant le merge (le check
  « Contract pins » l'impose).
