# Installation et utilisation

AlexTech Skills suit le format ouvert Agent Skills. Le dossier d'une compétence contient un fichier `SKILL.md` et peut inclure des ressources complémentaires (par exemple `references/`, `scripts/` ou `assets/`).

> **Important :** le format du dépôt est portable, mais la disponibilité de l'installation varie selon le produit, le type de compte, l'espace de travail et la version de l'application. Un fichier compatible ne garantit pas qu'une interface donnée propose une fonction d'import.

## 1. Télécharger une compétence

Depuis GitHub, téléchargez le dépôt en ZIP, puis extrayez-le. Pour installer uniquement une compétence, conservez son dossier complet.

Compétence actuelle :

```text
skills/
└── embedded-systems-engineer/
    ├── SKILL.md
    ├── references/
    └── evals/
```

Pour un import ZIP qui attend une compétence unique, créez une archive dont la racine contient directement le dossier `embedded-systems-engineer/` (et non tout le dépôt, sauf si le produit accepte les dépôts multi-compétences).

## 2. Claude Code

Pour une installation personnelle sur la machine :

- macOS / Linux : `~/.claude/skills/embedded-systems-engineer/`
- Windows : `%USERPROFILE%\.claude\skills\embedded-systems-engineer\`

Copiez le dossier complet de la compétence à cet emplacement. Le fichier doit donc se trouver ici :

```text
~/.claude/skills/embedded-systems-engineer/SKILL.md
```

Pour une compétence partagée avec un projet, placez-la plutôt dans :

```text
<projet>/.claude/skills/embedded-systems-engineer/SKILL.md
```

Claude Code peut alors charger la compétence lorsqu'elle est pertinente. Vous pouvez aussi l'invoquer avec `/embedded-systems-engineer` lorsque le nom de commande est disponible.

Documentation officielle : [Claude Code — Skills](https://code.claude.com/docs/en/skills).

## 3. Claude.ai

Si votre interface Claude propose l'import de compétences personnalisées :

1. Ouvrez la gestion des Skills dans les paramètres ou l'espace de personnalisation.
2. Choisissez l'option d'ajout/import d'une compétence.
3. Importez une archive ZIP contenant le dossier complet `embedded-systems-engineer/`.
4. Vérifiez que `SKILL.md` est à la racine de ce dossier et que le dossier `references/` est conservé.

Les menus et conditions d'accès peuvent varier. Si l'import n'est pas proposé dans votre compte, utilisez Claude Code ou une autre surface prenant en charge Agent Skills.

Documentation : [Agent Skills — Claude Platform](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview).

## 4. ChatGPT

Les Skills sont disponibles uniquement sur les surfaces et comptes éligibles. Selon la documentation OpenAI, l'accès dans ChatGPT dépend notamment du type d'espace de travail et de la disponibilité du produit. Les Skills sont également pris en charge dans certains produits OpenAI comme Codex.

Si votre compte ChatGPT affiche la gestion des Skills et l'import :

1. Ouvrez **Plugins**, puis l'onglet **Skills**.
2. Sélectionnez **Add**, puis **Upload from your computer**.
3. Importez le ZIP de la compétence complète.
4. Vérifiez le résultat du contrôle de sécurité et installez la compétence si elle est acceptée.

Si l'onglet Skills ou l'import n'apparaît pas, cela signifie que cette surface ou ce compte ne propose pas actuellement cette option. Ne supposez pas qu'un abonnement ou un client donné donne automatiquement accès à toutes les fonctions.

Documentation officielle : [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) et [Using skills — OpenAI Academy](https://openai.com/academy/skills/).

## 5. Bonnes pratiques de sécurité

- Examinez toujours le contenu d'une compétence avant de l'installer.
- Vérifiez les scripts et commandes avant de les exécuter.
- N'ajoutez jamais de clés API, mots de passe Wi-Fi, certificats privés ou secrets dans le dépôt.
- Les instructions d'une compétence ne remplacent ni les politiques de sécurité de la plateforme ni la validation humaine.
- Pour les interventions électriques ou les systèmes critiques, faites réaliser les vérifications physiques par une personne qualifiée.

## 6. Vérification après installation

Testez la compétence avec une demande représentative, par exemple :

> Je veux interfacer un capteur alimenté en 5 V avec un microcontrôleur dont les GPIO fonctionnent en 3,3 V. Aide-moi à vérifier la compatibilité électrique avant de proposer le câblage.

Une réponse de qualité doit demander la référence exacte du capteur et du microcontrôleur si elles manquent, distinguer les faits vérifiés des hypothèses, vérifier les limites électriques dans les documents fabricants et ne jamais conseiller de relier directement un signal 5 V à une entrée non tolérante au 5 V.

Pour les tests formels, utilisez les scénarios de [evals/cases.md](skills/embedded-systems-engineer/evals/cases.md).
