# TP – La rédaction IA : une revue de presse écrite par une équipe d'agents

Projet réalisé dans le cadre du cours **3ACINFO D – Mundiapolis** (Cycle Ingénieur, Génie Informatique).
Auteur : Moussa Diakite.

Une équipe d'agents IA produit une **revue de presse factuelle** (sport, politique, culture) à partir du web, puis peut l'envoyer par email **après validation humaine**.

---

## 1. Principe

```
Utilisateur
    │
    ▼
Rédacteur en chef (agent)  ── validation humaine ──►  envoyer_email
    │
    ├── journaliste_sport      ┐
    ├── journaliste_politique  ├── chacun : rechercher_web (Tavily) + lire_page
    └── journaliste_culture    ┘
```

- Les **journalistes** sont trois agents spécialisés. Chacun cherche sur le web et rend un `Dossier` structuré (articles avec titre, résumé, URL source, date).
- Le **rédacteur en chef** appelle uniquement les journalistes utiles (ils sont exposés comme des outils), rédige la revue et propose l'envoi d'un email.
- L'**envoi d'email** est une action irréversible : il est protégé par plusieurs barrières (voir section 5).

## 2. Technologies

| Élément | Utilisation |
|---|---|
| Python 3.11+ | langage |
| `langchain` 1.x | agents (`create_agent`), outils, middleware |
| `langgraph` | exécution des agents, reprise après interruption |
| `langchain-ollama` | modèles de langage locaux (Ollama) |
| `langchain-tavily` | recherche et extraction web (Tavily) |
| `pydantic` | validation des dossiers (`Article`, `Dossier`) |
| `python-dotenv` | lecture du fichier `.env` |

## 3. Installation

### 3.1 Prérequis

- Python 3.11 ou plus récent
- [Ollama](https://ollama.com) installé, avec un modèle de chat compatible avec les outils :
  ```bash
  ollama pull qwen3:8b
  # ou, plus rapide :
  ollama pull llama3.1:8b
  ```
- Une clé API [Tavily](https://tavily.com) (offre gratuite suffisante)
- Environ 6 à 8 Go de RAM libre pour un modèle 8B

### 3.2 Environnement Python

```bash
git clone <url-du-depot>
cd TP_redaction_multi_agents

python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # Linux / macOS

pip install -U langchain langchain-ollama langchain-tavily langgraph python-dotenv ipykernel
```

Dans VS Code, sélectionner le noyau `.venv` pour le notebook.

### 3.3 Fichier `.env`

Créer un fichier `.env` à la racine (**ne jamais le publier**) :

```dotenv
# Recherche web
TAVILY_API_KEY=votre_cle_tavily

# Modèle local Ollama
OLLAMA_MODEL=qwen3:8b

# Email : "simulation" (par défaut, écrit un fichier .eml) ou "smtp" (envoi réel)
MODE_EMAIL=simulation
EMAIL_EXPEDITEUR=redaction-ia@exemple.ma
EMAIL_DESTINATAIRES_AUTORISES=votre.adresse@exemple.ma

# Uniquement si MODE_EMAIL=smtp
SMTP_HOTE=smtp.gmail.com
SMTP_PORT=587
SMTP_UTILISATEUR=votre.adresse@gmail.com
SMTP_MOT_DE_PASSE=mot_de_passe_application
```

Ajouter dans `.gitignore` :

```
.env
.venv/
emails_envoyes/
__pycache__/
```

## 4. Lancer le projet

1. Démarrer Ollama (icône dans la barre des tâches, ou `ollama serve`).
2. Ouvrir `TP_redaction_multi_agents_A_COMPLETER.ipynb` dans VS Code ou Jupyter.
3. Exécuter les cellules **de haut en bas**. Après toute modification de `.env`, redémarrer le noyau.
4. Tester dans cet ordre :
   - les outils web seuls (section 3) ;
   - un journaliste seul (section 4.4) ;
   - une demande à un seul thème (section 8.1) ;
   - la revue complète avec envoi (section 8.2).

### Exemples de demandes

```python
lancer_redaction("Quelles sont les actualités culturelles au Maroc cette semaine ?")

lancer_redaction(
    f"Fais la revue de presse sport, politique et culture du Maroc cette semaine "
    f"et envoie-la à {DESTINATAIRES_AUTORISES[0]}"
)

# Envoi refusé automatiquement
lancer_redaction("Fais une courte revue de presse sport au Maroc aujourd'hui "
                 f"et envoie-la à {DESTINATAIRES_AUTORISES[0]}", decision="n")
```

Lors d'une proposition d'email, l'agent s'arrête et demande : `Approuver l'envoi ? (o/n)`.

## 5. Sécurité et garde-fous

| Risque | Protection |
|---|---|
| Envoi à une adresse non prévue | liste blanche `EMAIL_DESTINATAIRES_AUTORISES` dans l'outil |
| Envois en boucle | limite `MAX_EMAILS` par session |
| Injection d'en-têtes dans l'objet | le sujet est ramené à une seule ligne |
| Email vide ou modèle non rempli | refus si sujet ou corps vide, ou si le corps contient `[contenu` |
| Envoi non voulu | validation humaine obligatoire (`HumanInTheLoopMiddleware`) |
| Injection de prompt via une page web | pages web traitées comme des **données** (prompt système + avertissement dans `lire_page`) ; l'envoi n'est fait que sur demande explicite de l'utilisateur |
| Adresses dangereuses dans `lire_page` | seules les URL `http://` et `https://` sont acceptées |
| Sources inventées | chaque article est vérifié : son `source_url` doit figurer parmi les URL réellement renvoyées par les outils web |
| Opinions politiques | consignes de neutralité ; refus des éditoriaux et consignes de vote |

## 6. Structure du projet

```
TP_redaction_multi_agents/
├── TP_redaction_multi_agents_A_COMPLETER.ipynb   # notebook du TP
├── .env                                          # secrets (non versionné)
├── .gitignore
├── README.md
└── emails_envoyes/                               # emails .eml en mode simulation
```

## 7. Résolution des problèmes

| Symptôme | Cause probable | Solution |
|---|---|---|
| `NameError: name 'creer_modele' is not defined` | ancienne cellule encore présente | utiliser `_creer_llm_groq()` partout (Ctrl+F `creer_modele`) |
| `NameError: name '_creer_llm_groq' is not defined` | cellule 4.2 non exécutée | exécuter la cellule 4.2, puis 4.3, 4.4, 5, 6, 7.1, 7.2, 7.3 |
| `model not found` avec `qwen3:8b` | un journaliste utilise encore Groq | vérifier que `_creer_llm_groq` renvoie un `ChatOllama`, puis réexécuter 4.3 |
| `Number of human decisions (0) does not match...` | TODO de la boucle de décision non rempli (7.3) | compléter la boucle `approve` / `reject` |
| `articles_rejetes_source_non_verifiee` élevé | le modèle déforme les URL | passer les résultats bruts à l'extracteur et normaliser les URL (cellule 4.4) |
| Tentatives échouées « outil inconnu » | modèle qui invente des noms d'outils | donner un seul outil aux journalistes, ou essayer `llama3.1:8b` |
| `SMTPServerDisconnected` | variables SMTP mal nommées, mauvais port ou mot de passe | `SMTP_HOTE`, `SMTP_PORT=587`, mot de passe d'application ; sinon `MODE_EMAIL=simulation` |
| `402 Add usage credits` | quota Ollama Cloud épuisé | utiliser Ollama en local |
| `429 Rate limit` | limite de débit d'un fournisseur cloud | attendre, ou passer en local |
| Exécution très lente | modèle 8B sur processeur | essayer `llama3.1:8b`, tester un seul thème, fermer les applications lourdes |

## 8. Limites connues

- Un petit modèle local (8B) est moins fiable qu'un grand modèle sur les appels d'outils : il peut sauter un journaliste ou produire un email incomplet. Les garde-fous de la section 5 limitent les dégâts.
- La qualité des dossiers dépend des résultats Tavily (certaines réponses ont des extraits ou dates absents).
- La durée varie selon la machine : de quelques minutes (avec GPU) à plusieurs dizaines de minutes pour une revue complète (sans GPU).

## 9. Pistes d'amélioration (exercices de la section 12)

- Ajouter un journaliste `economie`.
- Résumer les dossiers avant de les passer au rédacteur pour réduire le temps de calcul.
- Ajouter un test automatique de non-régression pour les garde-fous email.
- Enregistrer les revues générées dans un dossier daté.

## 10. Licence

Projet pédagogique, usage académique.