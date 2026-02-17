# Bienvenue sur la WIKI d'Ambulon !


## Vérifier la version de python
**python --version**

Python 3.12.10

## Créer l'environnement virtuel
**mkdir python_envs**

**cd python_envs**

**python -m venv ambulon_env**

**ambulon_env\Scripts\activate.bat**

## Installer Ambulon (ici pour la version 3.0.5)
**pip install pip install https://github.com/warchosian/ambulon/raw/main/dist/ambulon-3.0.5-py3-none-any.whl**

## Verifier la version d'Ambulon 
**ambulon --version**
Ambulon version 3.0.0

## Proposition d'organisation
C:\Users\user\projects
   - ambulon
      - config
   - gitlab # differents dépots gitlab code/wiki
      - sireines
      - sireines.wiki
      ...
       - 
## Definir la variable d'environnement AMBULON_HOME
**Cette variable d'environnement permet d'avoir accès à la configuration de tous les outils d'ambulon, quelque soit l'endroit om l'appel d'ambulon se fait%
(ambulon_env) C:\Users\user\projects\gitlab>echo %AMBULON_HOME%
C:\Users\user\projects\ambulon

## Pour l'utilisation de gitlab-clone
**s'assurer que le repertoire config est bien accessible, soit par la variable d'environnement AMBULON_HOME soit en étant dans un repertoire de lancement où figure le repertoire config**
Pour information, le repertoire config comporte ces fichiers, propres à chaque outil

```text
(ambulon_env) C:\Users\user\projects\ambulon>

**tree /F /A config**

Structure du dossier pour le volume SYSTEM

Le numéro de série du volume est 0000007B 8877:4110

C:\USERS\USER\PROJECTS\AMBULON\CONFIG
    - gitlab.yaml
    - gitlab.yaml.example
    - piag.yaml
    - piag.yaml.example
    - README.md
    - wikisi.yaml
    - wikisi.yaml.example
```

**ouvrir le fichier config\gitlab.yaml**
**mettre à jour le token d'accès à Gitlab
token: "glpat-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx" # Replace with your GitLab Personal Access Token
**mettre à jour cette ligne en faisant attention de mettre des / pour la séparations des répértoires (adapter à votre contexte)**
base_clone_dir: "C:/Users/user/projects/gitlab"

**mkdir gitlab**

**cd gitlab**

**ambulon gitlab-clone -o .**

```text
DEBUG: app.cli.cli main() function entered.
2026-01-23 09:24:50,956 [INFO] app.core.config_loader: [CONFIG] v3.0.0 resolved: C:\Users\user\projects\ambulon\config\gitlab.yaml (base=C:\Users\user\projects\ambulon, source=AMBULON_HOME)
2026-01-23 09:24:50,966 [INFO] app.gitlab.commands.gitlab_clone: Found 2 repositories to process.
2026-01-23 09:24:50,967 [INFO] app.gitlab.commands.gitlab_clone: Cloning 'sireines.wiki' from 'https://gitlab-forge.din.developpement-durable.gouv.fr/snum/pnm3/produits/rh/sireines/sireines.wiki.git'...
2026-01-23 09:24:54,850 [INFO] app.gitlab.commands.gitlab_clone: Successfully cloned 'sireines.wiki'.
2026-01-23 09:24:54,852 [INFO] app.gitlab.core.monofile: Flattening wiki repo C:\Users\user\projects\gitlab\sireines.wiki -> C:\Users\user\projects\gitlab\sireines.rag\sireines.wiki-flattened
```

**La ligne de début de log indique ici que la localisation de config est bien résolue**
2026-01-23 09:24:50,956 [INFO] app.core.config_loader: [CONFIG] v3.0.0 resolved: C:\Users\user\projects\ambulon\config\gitlab.yaml (base=C:\Users\user\projects\ambulon, source=AMBULON_HOME)

---------------
## Recuperation des informations de la WIKISI

- Cas favorable : le VPN est bien en place

**ambulon wikisi-sync-api**

```text
DEBUG: app.cli.cli main() function entered.
2026-02-13 08:59:46,792 [INFO] app.wikisi.commands.wikisi_sync_api: [START] Starting wikisi-sync-api module.
2026-02-13 08:59:46,794 [WARNING] app.wikisi.commands.wikisi_sync_api: Warning: WikiSI API Token is not configured. API requests might fail if authentication is required.
2026-02-13 08:59:46,823 [INFO] app.wikisi.core.api_client: Fichier 'wikisi-data\enumerations.json' trouvé et chargé.
2026-02-13 08:59:46,855 [INFO] app.wikisi.commands.wikisi_sync_api: Synchronizing enumerations from WikiSI API...
2026-02-13 08:59:59,592 [INFO] app.wikisi.commands.wikisi_sync_api: Synchronizing applications from WikiSI API...
2026-02-13 09:01:22,609 [INFO] app.wikisi.commands.wikisi_sync_api: Generating AI-ready application formats...
2026-02-13 09:01:24,366 [INFO] app.wikisi.core.api_client: Fichier 'wikisi-data\applicationsIA.json' construit et chargé.
2026-02-13 09:01:24,780 [INFO] app.wikisi.core.api_client: Fichier 'wikisi-data\applicationsIA_mini.json' construit et chargé.
2026-02-13 09:01:24,783 [INFO] app.wikisi.commands.wikisi_sync_api: [SUCCESS] WikiSI API synchronization completed.
```

**tree /F wikisi-data**

```text
Structure du dossier pour le volume Seagate-APPSAVE
Le numéro de série du volume est 000000BF 0061:268F
G:\WARCHOLIFE\WARCHODEVPLACE\GITLAB_APPLICATIONS\AMBULON\WIKISI-DATA
    applicationsIA.json
    applicationsIA_mini.json
    enumerations.json

Aucun sous-dossier existant
```
- Cas défavorable : le VPN n'est pas activé : ùessages d'erreur obtenus

**ambulon wikisi-sync-api**

```text
DEBUG: app.cli.cli main() function entered.
2026-02-13 08:55:40,377 [INFO] app.wikisi.commands.wikisi_sync_api: [START] Starting wikisi-sync-api module.
2026-02-13 08:55:40,377 [WARNING] app.wikisi.commands.wikisi_sync_api: Warning: WikiSI API Token is not configured. API requests might fail if authentication is required.
2026-02-13 08:55:40,379 [INFO] app.wikisi.core.api_client: Fichier 'wikisi-data\enumerations.json' trouvé et chargé.
2026-02-13 08:55:40,439 [INFO] app.wikisi.commands.wikisi_sync_api: Synchronizing enumerations from WikiSI API...
2026-02-13 08:55:40,504 [ERROR] app.wikisi.commands.wikisi_sync_api: ================================================================================
2026-02-13 08:55:40,506 [ERROR] app.wikisi.commands.wikisi_sync_api: Erreur de connexion: Impossible de résoudre le nom de domaine WikiSI
2026-02-13 08:55:40,506 [ERROR] app.wikisi.commands.wikisi_sync_api:
2026-02-13 08:55:40,507 [ERROR] app.wikisi.commands.wikisi_sync_api: CAUSE PROBABLE:
2026-02-13 08:55:40,507 [ERROR] app.wikisi.commands.wikisi_sync_api:   - Vous devez être connecté au VPN pour accéder au serveur WikiSI       
2026-02-13 08:55:40,507 [ERROR] app.wikisi.commands.wikisi_sync_api:   - Vérifiez que votre connexion VPN est active
2026-02-13 08:55:40,508 [ERROR] app.wikisi.commands.wikisi_sync_api:
2026-02-13 08:55:40,508 [ERROR] app.wikisi.commands.wikisi_sync_api: SI LE PROBLEME PERSISTE:
2026-02-13 08:55:40,509 [ERROR] app.wikisi.commands.wikisi_sync_api:   - Le serveur WikiSI (wikisi.e2.rie.gouv.fr) n'est peut-être pas atteignable
2026-02-13 08:55:40,509 [ERROR] app.wikisi.commands.wikisi_sync_api:   - Contactez l'administrateur système
2026-02-13 08:55:40,509 [ERROR] app.wikisi.commands.wikisi_sync_api: ================================================================================
```
## Extraire une application (ex SIREINES)
**cd wikisi-data**

**ambulon wikisi-extract applicationsIA_mini.json --name SIREINES**
```text
DEBUG: app.cli.cli main() function entered.
2026-02-13 09:38:21,493 [INFO] app.wikisi.commands.wikisi_extract_json: [START] Starting wikisi-extract-json module.
2026-02-13 09:38:21,631 [INFO] app.wikisi.core.extractor: [FILTER] Nom 'SIREINES' -> 1 resultat(s)
2026-02-13 09:38:21,632 [INFO] app.wikisi.core.extractor: [INFO] Extracting 1 application(s) to JSON...
2026-02-13 09:38:21,633 [INFO] app.wikisi.core.extractor: [INFO] Input:  applicationsIA_mini.json
2026-02-13 09:38:21,633 [INFO] app.wikisi.core.extractor: [INFO] Output: applicationsIA_mini_SIREINES.json
2026-02-13 09:38:21,703 [INFO] app.wikisi.core.extractor: [INFO] Wrote 6750 bytes to applicationsIA_mini_SIREINES.json
2026-02-13 09:38:21,703 [INFO] app.wikisi.core.extractor: [INFO] Metadata included: Yes
2026-02-13 09:38:21,703 [INFO] app.wikisi.core.extractor: [SUCCESS] JSON file created: applicationsIA_mini_SIREINES.json
2026-02-13 09:38:21,704 [INFO] app.wikisi.core.extractor:           Contains 1 application(s) (0.1% of original)
2026-02-13 09:38:21,704 [INFO] app.wikisi.core.extractor:           Metadata: Included

✓ Extraction successful!
```

-> JSON file created: applicationsIA_mini_SIREINES.json


## wikisi-extract a de nombreuses options
**ambulon wikisi-extract --help**
```text
DEBUG: app.cli.cli main() function entered.
usage: ambulon [-h] [--output OUTPUT] [--config CONFIG] [--verbose] [--quiet] [--range RANGE] [--name NAME] [--id ID]
               [--preserve-structure] [--no-preserve-structure] [--include-metadata] [--no-include-metadata]
               [--split-dir SPLIT_DIR]
               input_file

Extracts and filters applications from a JSON file, creating a new JSON file with only the selected applications. Supports
filtering by range, name, or ID. Configuration Hierarchy (from highest to lowest priority): 1. Command-line arguments 2. YAML      
configuration file (--config, e.g., config/wikisi.yaml) 3. Environment variables (e.g., WIKISI_EXTRACT_PRESERVE_STRUCTURE) 4.      
Default values

positional arguments:
  input_file            Path to input JSON file.

options:
  -h, --help            show this help message and exit
  --output OUTPUT, -o OUTPUT
                        Output JSON file path (default: input_FILTER.json, or input.json without filter).
  --config CONFIG, -c CONFIG
                        Path to a YAML configuration file (e.g., config/wikisi.yaml).
  --verbose, -v         Enable verbose logging.
  --quiet, -q           Suppress most output messages.
  --range RANGE, -r RANGE
                        Select range of applications (e.g., "1-3", "-5" for last 5, "10-" from 10 to end).
  --name NAME, -n NAME  Filter applications by name (case-insensitive substring match).
  --id ID, -i ID        Filter applications by ID (case-insensitive substring match).
  --preserve-structure  Preserve original JSON structure (default: True).
  --no-preserve-structure
                        Do not preserve original JSON structure.
  --include-metadata    Include metadata in output JSON (default: True).
  --no-include-metadata
                        Do not include metadata in output JSON.
  --split-dir SPLIT_DIR
                        Directory to generate separate files for each application.
```

## Convertir un json en md (par ex applicationsIA_mini_SIREINES.json)
Ceci pour alimenter le RAG

**ambulon json2md applicationsIA_mini_SIREINES.json**   
```text
DEBUG: app.cli.cli main() function entered.
[SUCCESS] Markdown file created: applicationsIA_mini_SIREINES.md
```

## Generation de fichier html (en mode kroki) à partir de fichier markdown contenant des diagrammes (plantuml, mermaid, graphviz,...)
**ambulon md2html doc\analyse.md** 

```text
DEBUG: app.cli.cli main() function entered.
2026-02-13 10:33:50,127 [INFO] app.conversion.commands.md2html: md2html PlantUML context: method=kroki, java_available=True, env_checked=True, env_jar_present=True, env_jar_exists=True, env_jar_path=G:/WarchoLife/WarchoDevplace/Gitlab_Applications/tools/plantuml/plantuml-1.2026.1.jar, cli_jar_present=False, cli_jar_exists=False, cli_jar_path=None
2026-02-13 10:33:50,127 [INFO] app.conversion.commands.md2html: md2html PlantUML mode: kroki
2026-02-13 10:33:55,099 [INFO] app.conversion.commands.md2html: ✓ Conversion md2html reussie !
2026-02-13 10:33:55,099 [INFO] app.conversion.commands.md2html: Fichier produit : doc\analyse.html
2026-02-13 10:33:55,100 [INFO] app.conversion.commands.md2html: All 6 diagrams converted to SVG successfully
```

## Generation de fichier html (en mode jar) à partir de fichier markdown contenant des diagrammes (plantuml, mermaid, graphviz,...)
**ambulon md2html doc\analyse.md --plantuml-method jar**
```text
DEBUG: app.cli.cli main() function entered.
2026-02-13 10:40:57,795 [INFO] app.conversion.commands.md2html: md2html PlantUML context: method=jar, java_available=True, env_checked=True, env_jar_present=True, env_jar_exists=True, env_jar_path=G:/WarchoLife/WarchoDevplace/Gitlab_Applications/tools/plantuml/plantuml-1.2026.1.jar, cli_jar_present=False, cli_jar_exists=False, cli_jar_path=None
2026-02-13 10:40:57,795 [INFO] app.conversion.commands.md2html: md2html PlantUML mode: jar
2026-02-13 10:41:09,328 [INFO] app.conversion.commands.md2html: ✓ Conversion md2html reussie !
2026-02-13 10:41:09,328 [INFO] app.conversion.commands.md2html: Fichier produit : doc\analyse.html
2026-02-13 10:41:09,328 [INFO] app.conversion.commands.md2html: All 6 diagrams converted to SVG successfully
```

