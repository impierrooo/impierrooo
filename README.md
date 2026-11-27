# Pierre Montaret

Développeur full-stack en alternance. Je construis des systèmes complets et
je les mène jusqu'en production : PHP, Python, TypeScript, et je passe du
serveur à l'interface sans me cantonner à une case. Ce qui revient partout,
c'est le soin porté à ce qui rend un système fiable. L'IA a élargi ce que je
peux construire seul, et la finance et la sécurité reviennent dans presque
tout ce que je touche.

---

## En alternance

Je travaille sur NSICA, un ERP pour établissements d'enseignement qui équipe
les écoles du groupe Adonis comme des écoles externes, et sur SICA, le
système historique qu'il remplace et qui tourne encore en production. J'y
touche au front comme au back, une API REST en Laravel et une interface
React. Je vais du ticket Jira à la merge request, conception, code, tests et
relecture.

J'y ai conçu toute la brique de visioconférence, adossée à BigBlueButton,
replays compris, et je mène le module des contrats d'alternance : CERFA,
avenants, ruptures, signatures, transmission aux OPCO. J'ai aussi écrit le
moteur d'emplois du temps, le support par tickets et la messagerie en temps
réel entre professeurs et apprenants.

L'équipe technique compte 19 personnes. Le DSI me délègue directement une
part des sujets, je relis les merge requests de l'équipe et j'encadre
jusqu'à 5 stagiaires en parallèle. Pour la suite, j'ai autant envie de faire
avancer un projet et une équipe que d'écrire du code.

**Maverick** - la chaîne d'agents IA qui traite les tickets de Groupe
Adonis. Je l'ai conçue et développée seul, au-dessus de Claude Code. Toutes
les cinq minutes, elle lit les forums Discord de signalements et de demandes
et les alertes du monitoring. Elle écarte ce qui est déjà traité, demande à
l'auteur ce qui manque, crée le ticket, écrit son plan, le correctif et ses
tests, puis ouvre la merge request. Quand il le faut, elle enquête dans la
base et sur les serveurs avant de corriger. Un humain relit et fusionne, et
elle prévient alors le demandeur. Un orchestrateur répartit le travail entre
14 sous-agents spécialisés, et 10 garde-fous par hooks bloquent ce qui ne
doit pas partir : un push sans contrôle, une écriture en base, une
suppression. Ce qui se décide avec une condition ne passe jamais par un
modèle. Après chaque ticket, elle range ce qu'elle a appris pour le suivant.
Elle tourne en conteneurs sur sa propre VM, déployée par la CI, avec 677
tests. En un mois de service, elle a trié 237 demandes et mené 36 tickets à
terme. En médiane, sa merge request part moins d'un jour après le
signalement et un ticket coûte 24 €, et 18 de ses 24 merge requests n'ont
appelé aucun aller-retour de relecture. Elle est née de Dora, la même chaîne
que j'avais d'abord construite pour mon seul poste.

---

## Mes projets perso

Ils sont privés. Je peux en parler, pas encore montrer le code.

**Hermine** - une chaîne d'agents IA qui prépare l'avis d'une autorité
environnementale sur une étude d'impact. La rédactrice dépose les pièces
d'un dossier, de 700 à 2 600 pages, valide les enjeux proposés, puis
télécharge un projet d'avis de 13 à 18 pages, en Word, sur le modèle de son
service. Entre les deux, douze étapes s'enchaînent : lire chaque page,
reconnaissance de caractères comprise, en tirer des faits prouvés par une
citation et sa page, analyser la séquence éviter, réduire, compenser,
rédiger chaque partie, puis la faire relire par un agent qui ne l'a pas
écrite. 14 agents se partagent le travail, chaque étape est suivie d'un
contrôle par le code, et toutes les reprises sont bornées. Sur un dossier
réel tenu à l'écart, 821 pages, elle garde 845 faits sur 853 au contrôle de
citation, propose 7 enjeux qui couvrent les 5 de l'avis signé et rend 18
pages en 70 minutes. Claude Code, FastAPI, React et TypeScript, Docker, 240
tests, et une page sans aucune violation des règles d'accessibilité WCAG 2.2
AA. Un installateur la pose sur un poste Windows, la met à jour au lancement
et revient à la version précédente si la nouvelle ne démarre pas. Elle est
en service : ses utilisateurs s'en servent à plein temps.

**Financial** - un cockpit patrimonial avec un journal de trading préparé
pour l'analyse par IA. Multi-devises, simulateur fiscal, et un coach :
l'application construit le contexte complet d'une période, un modèle le
commente, sa réponse est validée par schéma et le score de discipline se
calcule en code, jamais par le modèle. FastAPI et SQLAlchemy derrière, React
et TypeScript devant, Docker autour. Auth Argon2id, une CI qui bloque le
code non typé ou signalé par l'analyse de sécurité, des sauvegardes
chiffrées chaque jour. Le projet où je soigne le plus la sécurité.

**Bot-trading** - un laboratoire qui cherche des stratégies de suivi de
tendance, construit pour ne pas me mentir. Il fait évoluer ses stratégies
sur 37 actifs, indices, secteurs, pays et cryptomonnaies, en journalier
depuis 1996. Une population de contrôle tourne sur du hasard, la sélection
se fait au pire cas, et 18 mois de données sont réservés que rien ne
sélectionne. En backtest sur 30 ans, frais comptés, la stratégie retenue
gagne 21,4 % par an contre 13,7 % pour les mêmes actifs achetés et gardés,
avec une pire perte de 27,7 % contre 55,7 %. Il a d'abord tourné sur
686 000 bougies horaires de cryptomonnaies. J'ai arrêté cette piste quand
les mesures ont montré qu'il n'y avait plus rien à capturer entre
cryptomonnaies, et gardé une de ses stratégies, sur BTC et ETH : elle tourne
depuis septembre 2026 en trois bots Freqtrade sur un serveur, suivis chaque
jour sur Discord, en simulation d'abord puis en réel depuis octobre. Rien
n'est laissé à l'intuition.

**Simulation ransomware** - un projet annuel d'école où j'ai reconstruit une
chaîne d'attaque ransomware complète, pour en comprendre les mécanismes du
côté de la défense. Le chiffrement et le déchiffrement des fichiers sont
écrits en assembleur x86-64 (NASM), avec un module de détection d'entropie.
Un serveur de commande et contrôle en Node.js distribue les clés et reçoit
les fichiers, avec deux interfaces : un tableau de bord de supervision et la
page de rançon côté victime. L'ensemble tourne dans Docker, en environnement
isolé. C'est le projet qui m'a le plus appris sur ce qui se passe réellement
sous le langage - registres, appels système, entropie d'un fichier chiffré.
Il n'a jamais été diffusé et ne le sera pas.

**Setup-wsl** - mon poste de dev tient dans un dépôt. Un script Bash
idempotent réinstalle tout d'un coup, paquets, git, SSH, secrets chiffrés,
que la machine soit neuve ou vieille de trois semaines. C'est aussi lui qui
déploie mes agents Claude Code, leurs garde-fous et leur suite de tests. Pas
glamour, mais je ne refais plus jamais ça à la main.

---

## Ma stack

| Domaine | Outils |
| --- | --- |
| Backend | PHP (Laravel, Slim), Python (FastAPI), Node.js (NestJS) |
| Frontend | React, TypeScript, JavaScript |
| Données | PostgreSQL, MySQL, SQLite, SQL |
| Infra & CI | Docker, Linux, Git, GitLab CI, GitHub Actions, Caddy |
| Qualité | Pest, PHPStan, Playwright, Vitest, pytest, ruff, mypy |
| IA | Claude Code (sous-agents, hooks, MCP, évaluations), intégration de modèles de langage (LLM) |
| Autres | C/C++, assembleur x86-64, Python embarqué, API REST, Swagger, UML, Jira, BigBlueButton |

---

## Me contacter

- [LinkedIn](https://www.linkedin.com/in/pierre-montaret)
- [pierre.montaret@gmail.com](mailto:pierre.montaret@gmail.com)
