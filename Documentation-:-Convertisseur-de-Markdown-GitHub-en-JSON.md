Ce script Python convertit le contenu Markdown de style GitHub, en particulier un journal des modifications (changelog), en un format JSON structuré. Le script utilise la bibliothèque `requests` pour récupérer le contenu Markdown à partir d'une URL GitHub et la bibliothèque `markdown2` pour convertir le Markdown en HTML.

### Fonctions :

#### 1. `fetch_markdown_from_github(github_url)`

Cette fonction récupère le contenu Markdown à partir d'une URL GitHub.

- **Paramètres :**
  - `github_url` (str) : L'URL du fichier Markdown brut sur GitHub.

- **Renvoie :**
  - `str` : Le contenu Markdown récupéré.

- **Exceptions :**
  - Lève une `Exception` si le code de statut de la réponse HTTP n'est pas 200.

#### 2. `markdown_to_json(md_content, json_file_path)`

Cette fonction convertit le contenu Markdown en un format JSON structuré et l'écrit dans un fichier JSON spécifié.

- **Paramètres :**
  - `md_content` (str) : Le contenu Markdown à convertir.
  - `json_file_path` (str) : Le chemin où le fichier JSON résultant sera enregistré.

- **Renvoie :**
  - Aucun.


### Remarques :

- Le script suppose que le Markdown en entrée suit une structure spécifique, où les versions sont marquées avec des balises HTML `<h2>`, et les éléments de liste `<li>` représentent les entrées du journal des modifications.
- La structure JSON résultante organise les données par version, chaque version contenant une liste d'entrées du journal des modifications.
- Assurez-vous d'avoir les bibliothèques requises (`requests` et `markdown2`) installées avant d'utiliser le script (`pip install requests markdown2`).