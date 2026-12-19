# Intelligence artificielle et Machine learning - basics

> [!NOTE]
> L'IA évolue très vite et la mode est de faire abstraction du code, ci-dessous quelques règles de base coté sécu et gestion d'agents :

1. Toujours spécifier les limites et règles de sécurité (`.agents/rules/*.md`, `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`) : validation humaine et interdiction des fuites
2. Limiter les serveurs MCP au strict nécessaire (lecture seule par défaut, transport local)
3. Limiter les dossiers de contexte, activer le mode sandbox et approuver les commandes au cas par cas
4. Exclure systématiquement les fichiers sensibles (`.env`, clés, builds, logs) via `.agentignore` / `.aiignore`
5. Gérer le cycle de vie des conversations : ne pas laisser un fil s'éterniser pour éviter la pollution de contexte et la dérive de l'agent

## Ressources

* [Guide ANSSI](https://cyber.gouv.fr/publications/recommandations-de-securite-pour-un-systeme-dia-generative)
* [OWASP LLM TOP 10](https://genai.owasp.org/llm-top-10/)
* [CERT FR 2026 CTI](https://www.cert.ssi.gouv.fr/uploads/CERTFR-2026-CTI-001.pdf)
* [Model Context Protocol (MCP)](https://modelcontextprotocol.io/)

## Concepts

| Concept IA | Définition |
|---|---|
| IA | Simule l'intelligence humaine à partir du ML |
| ML | Machine Learning, apprentissage et modèles prédictifs / probabilistes |
| IA générative | Sous-ensemble axé sur la création de contenu (texte, image, code...) |
| LLM | Large Language Model, entraîné sur un large ensemble de données pour simuler un langage humain |
| SLM | Small Language Model, modèle plus léger adapté aux tâches ciblées ou au local |
| Data | Analyse et statistiques |
| Word Embedding | Méthode de représentation vectorielle des mots pour l’apprentissage automatique |
| RAG | Retrieval-Augmented Generation : combine un moteur de recherche documentaire et un LLM pour répondre avec des faits récents/privés sans réentraînement |
| Vector DB | Base de données vectorielle (Chroma, Qdrant, Milvus, pgvector) stockant les embeddings pour la recherche par similarité |
| Réseau de neurones | Moteur de l'IA |
| Token | Unité de base de traitement du texte (mots, syllabes ou caractères) — coût et limite de contexte |
| Context Window | Quantité maximale de tokens que le modèle peut traiter en mémoire à un instant T |
| MCP | Model Context Protocol, protocole standard pour connecter l'agent à des outils et données externes |

## Fonctionnement détaillé du RAG (Retrieval-Augmented Generation)

Le **RAG** est une architecture qui connecte un LLM à une base de connaissances externe privée ou dynamique sans avoir besoin de réentraîner le modèle (*fine-tuning* coûteux).

```mermaid
flowchart LR
    A["Question utilisateur"] --> B["Génération d'embedding (requête)"]
    B --> C["Recherche sémantique (Vector DB)"]
    D["Documents / Fiches Markdown"] -->|Ingestion & Découpage| E["Embeddings vectoriels"]
    E --> C
    C -->|Top K extraits pertinents| F["Prompt augmenté : Question + Contexte"]
    F --> G["LLM (ex. Mistral, Llama, Claude)"]
    G --> H["Réponse sourcée et factuelle"]
```

### Le pipeline RAG en 3 étapes clés

1. **Phase d'indexation (Offline / Ingestion) :**
   * **Chunking** : Les documents sources (ex. fiches .md, PDF, tickets) sont découpés en petits morceaux de texte (*chunks*).
   * **Embedding** : Chaque extrait passe dans un modèle d'embedding qui le convertit en vecteur mathématique représentatif de son sens.
   * **Stockage** : Les vecteurs et métadonnées sont stockés dans une base vectorielle (*Vector DB* comme ChromaDB, Qdrant, PGVector).
2. **Phase de récupération (Retrieval) :**
   * Lorsque l'utilisateur pose une question, celle-ci est elle-même convertie en vecteur.
   * La base vectorielle effectue une recherche de similarité cosinus (*nearest neighbors*) pour extraire les k fragments les plus pertinents par rapport au sens de la question.
3. **Phase de génération (Generation) :**
   * Les fragments récupérés sont injectés dynamiquement dans la fenêtre de contexte du modèle avec la question.
   * Le LLM formule la réponse en s'appuyant sur des données réelles et vérifiables.

### Avantages majeurs en cybersécurité

* **Réduction drastique des hallucinations** : le modèle s'appuie sur des faits et sources documentées réelles.
* **Mise à jour instantanée** : pour actualiser les connaissances, il suffit d'ajouter ou modifier une fiche sans recalculer le modèle de base.
* **Confidentialité & Souveraineté** : utilisable 100 % en local (*air-gapped*) avec Ollama / vLLM et une base Chroma locale, sans faire fuiter de données sensibles vers le cloud.
* **Traçabilité** : permet de citer explicitement la fiche ou la source utilisée pour générer la réponse.

## Fichiers de configuration et cadrage (Agents / IDE)

Pour piloter et sécuriser un agent local sans saturer son contexte :

* **`AGENTS.md` :** point d'entrée standardisé à la racine du dépôt guidant les agents IA (routage, stratégie de contexte, workflows et conventions d'édition).
* **`.agentignore` / `.aiignore` (ou `.cursorignore`, `.claudeignore`) :** bloque l'indexation des secrets (`.env`), des dépendances (`node_modules`) et des builds lourds (`dist`, logs).
* **`.agents/rules/*.md` (ou `.agent/.rules.md`, `GEMINI.md`, `CLAUDE.md`) :** instructions système persistantes, contraintes de sécurité, style de code et actions interdites.
* **`ARCHITECTURE.md` :** vue d'ensemble technique, flux de données autorisés et patterns imposés dans le projet.
* **`SCRATCHPAD.md` :** bloc-notes temporaire partagé avec l'agent pour suivre l'état d'un refactoring complexe sans surcharger l'historique du fil.
* **`mcp_config.json` / `mcp.json` :** déclaration et restriction des outils et serveurs externes mis à disposition de l'agent.

### Mécanismes de personnalisation des agents

| Type | Fichier ou dossier | Portée | Usage recommandé |
| :--- | :--- | :--- | :--- |
| **Règles (`Rules`)** | `GEMINI.md`, `AGENTS.md`, `.agents/rules/*.md` | Contextuelle / Hiérarchique | Imposer les contraintes de sécurité, restrictions API/Git et conventions locales |
| **Compétences (`Skills`)** | `.agents/skills/<nom>/SKILL.md` | À la demande | Documenter des procédures multi-étapes et workflows réutilisables |
| **Plugins** | `plugins/<nom>/plugin.json` | Bundle | Regrouper compétences, règles et configurations MCP dans un même paquet |
| **Hooks** | `hooks.json` | Événement de cycle de vie | Exécuter des scripts ou contrôles automatisés à des étapes précises |
| **Serveurs MCP** | `mcp_config.json` / `mcp.json` | Intégration d'outils | Connecter l'agent à des outils externes cloisonnés et autorisés |


## Cycle de vie

1. Entraînement : création du modèle, affinage, tests, etc.
2. Déploiement : **Test et Audit de sécurité**, build, intégration, mise en prod
3. Production : MCO/MCS (Maintien en conditions opérationnelles et de sécurité)

### Principe du Word Embedding

* **Initialisation :** Chaque mot unique dans le corpus de texte est associé à un vecteur de nombres aléatoires.
* **Contexte :** L’algorithme examine ensuite chaque mot dans le contexte des mots qui l’entourent dans le corpus.
* **Ajustement :** Les vecteurs sont ajustés de manière à ce que les mots apparaissant dans des contextes similaires aient des vecteurs plus proches les uns des autres.
* **Résultat :** À la fin de ce processus, chaque mot est représenté par un vecteur qui encode une partie de son sens sémantique.

## Apprentissages

L'apprentissage se fait à partir d'une `knowledge base (KB)` :

* Soit l'IA réapprend totalement la KB
* Soit on utilise le `fine tuning` pour spécialiser le modèle sur la KB
* Soit on passe par du `RAG` pour interroger dynamiquement la KB sans réentraîner

## Attaques et vulnérabilités

* Porter atteinte aux critères D.I.C.T.
* Injection de requêtes (Prompt Injection), directement dans le prompt ou indirectement via un contenu externe (sites web, fichiers vérolés).
* Injections classiques (saisies utilisateurs non assainies, XSS, CSRF prompt injection, etc.).
* Infection, corruption du modèle, data poisoning.
* **Pollution de contexte et biais d'ancrage :** accumulation d'erreurs dans l'historique menant l'agent à s'obstiner dans une mauvaise direction.
* Manipulation du modèle / fonctionnalité non prévue (jailbreak, extraction d'instructions système).
* Fuite de données sensibles ou protégées du fait du modèle ou de l'absence de restriction de lecture locale.

## Bonnes pratiques : requêtes et gestion des agents

### Cadrage des requêtes

* Spécifier le contexte métier et la tâche : `répondre/agir en tant que <métier>` ou en anglais `act as <...>`
* Donner des contraintes claires et numérotées : `1. <...>, 2. <...>, 3. <...>`
* Préciser les contraintes négatives (ce qu'il **ne doit pas** modifier ou utiliser)
* Cibler les fichiers avec précision (`@src/fichier.ts`) plutôt que de laisser l'agent explorer tout le dépôt

### Commandes utiles pour l'Agent (Slash Commands)

L'utilisation de commandes permet de forcer le comportement de l'IA et d'éviter qu'elle ne code de manière chaotique. Si elles ne sont pas natives à ton outil, tu peux les utiliser comme mots-clés dans tes prompts.

* **/plan :** Force l'agent à se comporter en architecte. Il doit lister les étapes logiques d'un développement, les fichiers ciblés et les risques, sans écrire une seule ligne de code. Idéal pour amorcer une tâche.
* **/explain (ou /ask) :** Oblige l'agent à expliquer un comportement, un fichier ou une erreur, en lui interdisant strictement de modifier ou générer du code.
* **/fix :** Demande à l'agent de se concentrer exclusivement sur la résolution d'une erreur ciblée (souvent accompagné d'un copier-coller des logs).
* **/test :** Limite le périmètre de l'agent à la génération de tests unitaires ou d'intégration pour le composant ou le fichier ciblé.
* **/refactor :** Lance une session d'optimisation (clean code, renommage, factorisation) sans modifier le comportement fonctionnel de la cible. À utiliser souvent après un `/plan` validé.

### Hygiène des conversations (nouveau thread)

* **Règle d'or :** 1 tâche = 1 fil de discussion propre.
* Commiter le code fonctionnel avant d'ouvrir un nouveau fil.
* Couper court et relancer un fil dès que l'agent boucle ou échoue deux fois sur le même problème.
* Relancer un fil dès l'apparition de signaux de saturation (lenteur anormale, oubli des consignes de base, hallucinations).
* Pour des problèmes complexes : créer des `subagents` avec des rôles précis (exemple : un expert technique, un expert juridique qui vont dialoguer)

## Protection des données en PME (Anti-Fuite & Souveraineté)

Pour exploiter des agents LLM en PME sans exposer son patrimoine informationnel (secrets, code métier, données clients/RH) :

```mermaid
flowchart LR
    A["Donnée / Code / Prompt"] --> B{"Classification & Filtrage"}
    B -->|"Public / Anonymisé"| C["Passerelle / API Pro (Zero Data Retention)"]
    B -->|"Confidentiel / Métier"| D["Modèle Local / Privé (Ollama, vLLM, RAG local)"]
    B -->|"Secret (.env, Clés, PII)"| E["Blocage strict (.agentignore, Gitleaks, DLP)"]
```

### Les 5 grands principes opérationnels

1. **Classification et routage des flux** : interdire l'envoi de données critiques (secrets d'affaires, RGPD/PII, propriété intellectuelle) vers des LLM publics ; les orienter vers une instance locale (*Local-First* via Ollama/vLLM) ou hébergée sur cloud souverain dédié (voir les critères techniques et juridiques dans [Souveraineté — Gouvernance](../Dojo-101-Governance/README.md#souveraineté)).
2. **Filtrage technique à la source** : imposer `.agentignore` / `.aiignore` dans tous les dépôts et coupler un scanner de secrets en pré-commit (`gitleaks`) pour bloquer mécaniquement l'ingestion de `.env`, clés privées, dumps et configurations de production.
3. **Contrats API « Zero Data Retention » (ZDR)** : bannir les comptes grand public gratuits (*Shadow AI* qui réentraînent leurs modèles sur les prompts) au profit d'accès API/Entreprise garantissant contractuellement le non-entraînement et la purge immédiate des logs.
4. **Cloisonnement et moindre privilège (MCP / Outils)** : exécuter les agents dans un périmètre restreint (conteneur/sandbox), limiter les serveurs MCP en lecture seule par défaut et exiger une validation humaine (*Human-in-the-loop*) avant toute écriture ou requête externe.
5. **Anonymisation préalable** : remplacer systématiquement les noms de clients, adresses IP internes, domaines et identifiants par des variables génériques avant de soumettre un extrait de log ou de code à un modèle externe.

### Paramétrages clés pour une IA souveraine et confidentielle

#### 1. Poste de travail, IDE et agents IA

* **Télémétrie et opt-out entraînement :** activer le *Privacy Mode* dans l'IDE/outil, désactiver la télémétrie produit, le partage de métriques d'usage, les rapports d'incident automatiques et le réentraînement sur les prompts ou extraits de code.
* **Exclusions d'indexation :** maintenir un fichier `.agentignore` (et/ou `.aiignore`, `.cursorignore`, `.claudeignore`) à la racine de chaque dépôt pour bloquer `.env*`, clés privées (`*.pem`, `*.key`, `*.p12`), bases locales (`*.sqlite`, `*.kdbx`), logs et dossiers sensibles.
* **Mode Sandbox et approbation humaine :** verrouiller l'agent dans le répertoire de travail courant (*workspace*), désactiver l'accès réseau par défaut du sandbox, proscrire l'auto-approbation globale (*YOLO mode*) et imposer une confirmation humaine pour les commandes shell, réseau (`curl`, `wget`, `ssh`) et actions destructrices (`git push --force`, `rm`).
* **Hygiène des historiques et mémoires :** désactiver ou purger périodiquement les historiques de conversation, transcriptions locales et mémoires persistantes afin d'éviter l'accumulation de traces sensibles sur le poste.

#### 2. Inférence locale (*Local-First* / *Air-gapped*)

* **Écoute réseau restreinte :** lier le moteur d'inférence sur l'interface locale uniquement (`127.0.0.1`) ; ne jamais exposer Ollama, llama.cpp ou vLLM sans authentification et TLS sur `0.0.0.0`.
* **Origine et format des modèles :** télécharger les poids depuis des registres maîtrisés avec vérification d'empreinte (`SHA-256`), privilégier les formats sûrs (`safetensors`, `GGUF` vérifié) plutôt que `pickle`, et désactiver les téléchargements automatiques non contrôlés en environnement de production.
* **Stockage et RAG local chiffré :** héberger la base vectorielle (Chroma, Qdrant, pgvector) en local ou sur réseau privé, activer le chiffrement du disque/volume au repos (LUKS, BitLocker) et cloisonner les collections par niveau de sensibilité.

#### 3. API externes et Cloud souverain

* **Localisation et cadre juridique :** sélectionner des régions européennes et des hébergeurs qualifiés (ex. SecNumCloud) non soumis aux lois extraterritoriales pour les traitements sensibles.
* **Zero Data Retention (ZDR) et non-journalisation :** vérifier explicitement dans la console d'administration l'activation du *Training opt-out*, la désactivation de la rétention des prompts/réponses et l'absence de stockage pour revue humaine ou *abuse monitoring* lorsque le contrat le permet.
* **Gestion des clés API :** utiliser des clés dédiées par projet/environnement avec plafonds budgétaires et de débit (*rate limits*), rotation régulière et injection via variables d'environnement ou coffre-fort (jamais en clair dans le code).

#### 4. MCP, passerelle LLM, réseau et CI/CD

* **Serveurs MCP minimaux :** n'activer que les serveurs strictement nécessaires, privilégier le transport local (`stdio`) aux endpoints distants, et restreindre les jetons aux permissions minimales (lecture seule par défaut).
* **Passerelle LLM interne et DLP :** centraliser les appels sortants via un proxy interne (ex. LiteLLM) couplé à une liste blanche DNS/egress, une détection PII/secrets avant envoi (ex. Presidio) et une journalisation limitée aux métadonnées (horodatage, utilisateur, modèle, tokens) sans enregistrer le contenu des prompts sensibles.
* **Contrôle continu des secrets :** imposer un scan automatique en pré-commit et en CI/CD (`gitleaks`) pour bloquer toute fuite accidentelle générée par un agent.

#### Exemples de configuration minimale

```bash
# Inférence locale Ollama : écoute strictement locale et durée de rétention mémoire limitée
export OLLAMA_HOST="127.0.0.1:11434"
export OLLAMA_ORIGINS="http://127.0.0.1,http://localhost"
export OLLAMA_KEEP_ALIVE="5m"

# Injection sécurisée d'une clé API externe via variable d'environnement (jamais en dur)
export LLM_API_KEY="<votre_cle>"
```

```ini
# Exemple minimal de fichier .agentignore / .aiignore à la racine du dépôt
.env
.env.*
*.pem
*.key
*.p12
*.pfx
*.kdbx
*.sqlite
*.db
secrets/
logs/
dumps/
```

### Checklist synthétique de vérification

| Couche | Paramètre critique | Configuration attendue |
| :--- | :--- | :--- |
| **IDE / Agent** | Télémétrie & entraînement | Désactivés (*Privacy Mode* / *Opt-out*) |
| **Dépôt** | Fichier d'exclusion | `.agentignore` / `.aiignore` présent et à jour |
| **Exécution** | Sandbox & validations | Réseau coupé par défaut, validation humaine active |
| **Inférence locale** | Bind réseau | `127.0.0.1` uniquement (`OLLAMA_HOST`) |
| **API / Cloud** | Rétention & région | ZDR actif, région UE / Cloud souverain |
| **MCP / Proxy** | Périmètre & egress | Lecture seule par défaut, proxy interne + liste blanche |
| **CI / Git** | Scan de secrets | `gitleaks` actif en pré-commit et pipeline |

---

*Dojo-101 — [🏠 Sommaire principal](../README.md) • [📂 Sommaire du thème](./README.md) • [💖 Soutenir ce projet sur GitHub Sponsors](https://github.com/sponsors/Aif4thah/)*
