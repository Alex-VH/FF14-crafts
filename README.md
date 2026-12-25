<div align="center">

# 🛠️ Crafts et butins rentables – FF14

**Trouve ce qui rapporte le plus de gils sur ton monde : crafts, butin d'instance et monnaies spéciales.**

### 👉 [Ouvrir l'outil](https://alex-vh.github.io/FF14-crafts/)

Gratuit · Sans compte · Rien à installer · Mondes **Light** et **Chaos**

![Aperçu de l'outil avec le style « La Guilde des artisans »](apercu.png)

</div>

---

## 🚀 Bien démarrer

1. Ouvre l'outil et va dans l'onglet **Profil**.
2. Indique tes niveaux, ton avancée dans l'épopée, tes zones de récolte et ton marché de vente.
3. Choisis un onglet et lance la recherche. Elle prend d'une trentaine de secondes à deux minutes.
4. Clique sur le nom d'un objet pour voir le détail du calcul.

> [!TIP]
> Survole ou touche un titre de colonne pour savoir ce qu'il veut dire. Le bouton **Règles de calcul** explique tout le reste.

## ✨ Ce que fait l'outil

| Onglet | À quoi il sert |
|---|---|
| ⚒️ **Crafts** | Classe les crafts à ton niveau selon le gain estimé par jour, puis prépare l'itinéraire de récolte et de pêche et la liste de courses. |
| 🗝️ **Butin d'instance** | Indique quels objets farmer en donjon, défi ou raid, et s'il vaut mieux les vendre, les transformer ou les recycler. |
| 🪙 **Monnaies** | Compare ce que rapportent assignats, mémoquartz, gemmes bicolores, sceaux de compagnie, monnaies tribales, etc. |
| 👤 **Profil** | Regroupe tes réglages. Tu peux créer plusieurs profils, les exporter et les importer. |

**Dans la liste de courses**, tu peux choisir de payer un ingrédient en gils ou de l'échanger contre une monnaie spéciale, quand les deux sont possibles.

## 🎨 Styles

Trois styles sont intégrés : **Classique**, **La Guilde des artisans** et **Marché de Noël**. Tu les choisis en haut de la page.

![Aperçu de six styles](styles.jpg)

Les autres sont à télécharger :

| Style | Fichier |
|---|---|
| Atelier et verdure | [`atelier_et_verdure.css`](styles/atelier_et_verdure.css) |
| Atelier sylvestre enchanté | [`atelier_sylvestre_enchante.css`](styles/atelier_sylvestre_enchante.css) |
| Le Cabinet du maître artisan | [`cabinet_du_maitre_artisan.css`](styles/cabinet_du_maitre_artisan.css) |
| La Maison des chats | [`la_maison_des_chats.css`](styles/la_maison_des_chats.css) |

1. Ouvre le fichier voulu, puis clique sur l'icône de téléchargement (« Download raw file »).
2. Dans l'outil, clique sur **Charger un style** et sélectionne-le.

Il reste enregistré dans ton navigateur. **Retirer ce style** l'enlève.

<details>
<summary><strong>Créer ton propre style</strong></summary>

<br>

Un style est un simple fichier CSS. Sa première ligne donne le nom affiché dans la liste :

```css
/* Nom : Mon style */
:root {
  --bg: #f3f5f7;    /* fond de la page */
  --card: #ffffff;  /* fond des panneaux */
  --ink: #17212b;   /* texte */
  --mut: #5a6875;   /* texte secondaire */
  --line: #d5dce2;  /* bordures */
  --acc: #8a2b2b;   /* couleur principale */
  --on: #ffffff;    /* texte sur la couleur principale */
  --good: #1c6b45;  /* gains */
  --warn: #8a5200;  /* avertissements */
}
```

</details>

## 💾 Tes données

- Tes réglages restent **dans ton navigateur** : ils ne sont pas envoyés en ligne.
- Pour changer d'appareil ou de navigateur : **Profil** > **Exporter mes profils**, puis **Importer des profils** sur l'autre.
- Si tu effaces les données du navigateur, tes profils sont perdus. Garde un export de côté.

## ⚠️ À savoir

- **Vérifie toujours en jeu avant un gros achat.** Les prix sont relevés par des joueurs : ils peuvent être anciens ou incomplets.
- Les gains sont des **estimations**. L'outil ne prévoit ni les modes, ni les effets d'un patch.
- Les taux de butin sont des moyennes. Quand un taux n'est pas connu, l'outil l'indique au lieu de l'inventer.
- Le temps passé à récolter ou à pêcher n'est pas compté.
- La réputation tribale et les quêtes annexes ne sont pas vérifiées.

## ❓ Questions fréquentes

<details>
<summary><strong>L'outil ne propose presque rien</strong></summary>

<br>

Vérifie d'abord tes niveaux dans l'onglet Profil : ils démarrent à 1. Tu peux ensuite baisser « Ventes fiables par jour min. » ou cocher plus de types d'objets.

</details>

<details>
<summary><strong>« Universalis ne répond pas »</strong></summary>

<br>

Le service qui fournit les prix est peut-être surchargé. Attends une minute, puis réessaie.

</details>

<details>
<summary><strong>Un prix est faux</strong></summary>

<br>

Ouvre le détail de l'objet, clique sur **corriger** et tape le prix vu en jeu. Il est utilisé pendant 24 heures.

</details>

<details>
<summary><strong>Je ne vois pas la dernière version</strong></summary>

<br>

Recharge la page avec **Ctrl + F5**. Le numéro de version est affiché en bas de page, avec les nouveautés.

</details>

<details>
<summary><strong>Mon monde n'est pas dans la liste</strong></summary>

<br>

Seuls les centres de données européens Light et Chaos sont gérés.

</details>

## 🐛 Un bug, une idée ?

Signale-le sur le Discord où tu as trouvé le lien, ou dans l'onglet [**Issues**](https://github.com/Alex-VH/FF14-crafts/issues) de cette page. Précise ton navigateur et l'onglet concerné, et ajoute une capture si possible.

## 🙏 Sources

- [Universalis](https://universalis.app) : prix et historique des ventes
- [Teamcraft](https://ffxivteamcraft.com) : butins, pêche et boutiques
- [Tracky / XIVStats](https://xivstats.com) : taux de butin et de recyclage
- [xivapi](https://github.com/xivapi/ffxiv-datamining) : objets et recettes

Les données de butin, de pêche, de boutiques et de recyclage sont une copie du **23/12/2026**. Les prix, eux, sont demandés à chaque recherche.

---

<div align="center">
<sub>Outil de fan, sans lien avec Square Enix. FINAL FANTASY XIV est une marque de Square Enix.</sub>
</div>
