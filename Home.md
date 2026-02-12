# Welcome to the ambulon wiki!


## Vérifier la version de python
**python --version**

Python 3.12.10

## Créer l'environnement virtuel
**mkdir python_envs**

**cd python_envs**

**python -m venv ambulon_env**

**ambulon_env\Scripts\activate.bat**

## Installer Ambulon (ici pour la version 3.0.4)
**pip install pip install https://github.com/warchosian/ambulon/raw/main/dist/ambulon-3.0.4-py3-none-any.whl**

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
(ambulon_env) C:\Users\user\projects\ambulon>tree /F /A config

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

**exemple d'execution**
ambulon_env) C:\Users\user\projects\gitlab>ambulon gitlab-clone
DEBUG: app.cli.cli main() function entered.
2026-01-23 09:24:50,956 [INFO] app.core.config_loader: [CONFIG] v3.0.0 resolved: C:\Users\user\projects\ambulon\config\gitlab.yaml (base=C:\Users\user\projects\ambulon, source=AMBULON_HOME)
2026-01-23 09:24:50,966 [INFO] app.gitlab.commands.gitlab_clone: Found 2 repositories to process.
2026-01-23 09:24:50,967 [INFO] app.gitlab.commands.gitlab_clone: Cloning 'sireines.wiki' from 'https://gitlab-forge.din.developpement-durable.gouv.fr/snum/pnm3/produits/rh/sireines/sireines.wiki.git'...
2026-01-23 09:24:54,850 [INFO] app.gitlab.commands.gitlab_clone: Successfully cloned 'sireines.wiki'.
2026-01-23 09:24:54,852 [INFO] app.gitlab.core.monofile: Flattening wiki repo C:\Users\user\projects\gitlab\sireines.wiki -> C:\Users\user\projects\gitlab\sireines.rag\sireines.wiki-flattened

**La ligne de début de log indique ici que la localisation de config est bien résolue**
2026-01-23 09:24:50,956 [INFO] app.core.config_loader: [CONFIG] v3.0.0 resolved: C:\Users\user\projects\ambulon\config\gitlab.yaml (base=C:\Users\user\projects\ambulon, source=AMBULON_HOME)


