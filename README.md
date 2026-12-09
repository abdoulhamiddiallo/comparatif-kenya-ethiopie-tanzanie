# 🌍 Kenya · Éthiopie · Tanzanie, Le Comparatif Économique 2026

Application de données qui compare les trois locomotives de l'Afrique de l'Est sur 25 ans, de 2000 aux projections 2031 : croissance, niveau de vie, emploi, finances publiques, financement, commerce extérieur, institutions, chocs possibles, et un classement final.

👉 **Ouvrir l'application : https://abdoulhamiddiallo.github.io/comparatif-kenya-ethiopie-tanzanie/**

---

## 📊 Dashboard Preview

| Ordinateur | Téléphone |
|---|---|
| ![Accueil sur ordinateur](images/apercu-ordinateur.jpg) | ![Accueil sur téléphone](images/apercu-telephone.jpg) |

## 🏆 Key Results

- **Classement 2026** : Tanzanie 53,7 sur 100, Kenya 48,9, Éthiopie 47,8, sur 78 indicateurs notés répartis en neuf piliers.
- **175 indicateurs** et **57 séries annuelles** de 2000 à 2031, chacune comparée à la moyenne de l'Afrique subsaharienne.
- **42 chapitres** : PIB et croissance, niveau de vie, investissement et productivité, structure de la production, conditions de vie, inflation, emploi, finances publiques, monnaie, commerce extérieur, institutions, chocs, carte, simulateurs, quiz.
- **Rapport PDF de 65 pages** intégré, téléchargeable depuis l'application.

## 💼 Business Impact

L'application répond aux neuf questions qu'un investisseur, un banquier ou un décideur public se pose sur un pays :

1. Quelle économie progresse le plus vite ?
2. Cette progression dépasse-t-elle celle de la population ?
3. La croissance améliore-t-elle les conditions de vie ?
4. Sur quoi repose la création de richesse ?
5. L'économie crée-t-elle des emplois productifs et accessibles ?
6. L'État peut-il financer ses priorités durablement ?
7. Les entreprises peuvent-elles se financer à un coût soutenable ?
8. Le pays dépend-il de quelques produits ou de quelques partenaires ?
9. Quels chocs pourraient compromettre les progrès ?

## 🧭 Executive Summary

- **Kenya** : le plus riche par habitant (2 785 dollars en 2026) et la place financière de la région, mais le plus endetté (72,9 % du PIB) : les intérêts absorbent 42,7 % de ses recettes ordinaires.
- **Éthiopie** : la plus peuplée (135,5 millions d'habitants) et la plus rapide (+9,2 % prévus en 2026 par le FMI), mais la plus pauvre, avec des réserves de change limitées à 2,1 mois d'importations.
- **Tanzanie** : la plus régulière, celle qui investit le plus et dont l'inflation est la plus basse (4,0 %), en tête du classement général.

## 🔄 Pipeline

1. **Collecte** : FMI (Perspectives de l'économie mondiale, octobre 2026, jusqu'en 2031) et Banque mondiale (Indicateurs du développement dans le monde, indicateurs de gouvernance, enquêtes auprès des entreprises), interrogés par leurs API.
2. **Compléments sourcés** : banques centrales du Kenya, d'Éthiopie et de Tanzanie, Trésor et Bureau national de statistique du Kenya, Contrôleur du budget du Kenya, ministère des Finances de Tanzanie, Transparency International.
3. **Calculs** : croissance par habitant, productivité, écart de croissance avec la population, intérêts rapportés aux recettes, notes de 0 à 100 par indicateur, puis par pilier.
4. **Restitution** : une page HTML autonome, sans serveur, avec le rapport PDF intégré.

## 🔗 Lineage

Chaque graphique et chaque indicateur indique sa source et son année. Le chapitre « Sources et méthode » détaille les règles de notation, les années d'enquête et les limites de comparaison.

## 🏗️ Architecture

- Un seul fichier `index.html` : données, graphiques, carte et rapport PDF embarqués.
- Thème jour et thème nuit, recherche intégrée, affichage adapté au téléphone.
- Fonctionne hors connexion une fois ouvert.

## 🛠️ Tech Stack

HTML, CSS, JavaScript, Chart.js, D3.js, TopoJSON, Python (collecte et préparation des données), API FMI et Banque mondiale.

## ✅ Conclusion

Trois voisins, trois trajectoires : le Kenya mise sur les services et la finance, l'Éthiopie sur une croissance rapide tirée par l'investissement public, la Tanzanie sur la régularité et l'investissement. L'application permet de juger chaque modèle sur les mêmes critères, chiffres à l'appui.

## 💡 Final Thought

Construire pour explorer. Explorer pour comprendre. Et apprendre en chemin.

---

**Abdoul Hamid Diallo**, Microsoft Fabric Data Engineer · [LinkedIn](https://www.linkedin.com/in/abdoul-hamid-diallo-fabric-data-engineer/) · [Toutes mes applications](https://abdoulhamiddiallo.github.io/)
