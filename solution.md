---
title: "Bash - Introduction - Solution"
description: "Solution du challenge de la ressource Bash - Introduction"
show_toc: true
parent: "Bash - Introduction"
---

## Solution du challenge

Voici une solution possible pour le script `create-project.sh`. Ce n'est pas la seule : si ton script respecte les critères d'acceptation, il est tout aussi valable.

> Créer en une seule commande le dossier d'un projet, avec un script `.sh` exécutable qui contient déjà le shebang et un fichier `README.md` qui commence par un titre portant le nom du projet.

```bash
#!/bin/bash

# Dossier dans lequel tous les projets sont rangés
projects_dir="$HOME/Projets"

# Le nom du projet est le premier argument du script
project_name=$1

# Chemin du dossier du projet, construit à partir des deux variables précédentes
project_dir="$projects_dir/$project_name"

# Création du dossier du projet
echo "Création du dossier $project_dir"
mkdir -p "$project_dir"

# Création du README.md, avec un titre markdown qui porte le nom du projet
echo "Initialisation du fichier $project_dir/README.md"
echo "# Projet $project_name" > "$project_dir/README.md"

# Création du script, avec son shebang et le droit d'exécution
echo "Initialisation du fichier $project_dir/$project_name.sh"
echo '#!/bin/bash' > "$project_dir/$project_name.sh"
chmod +x "$project_dir/$project_name.sh"

echo "Projet $project_name initialisé"
```

### Quelques explications

- **Le dossier des projets** est défini une seule fois, dans la variable `projects_dir` en début de script. Pour ranger tes projets ailleurs, il suffit de modifier cette ligne. La variable d'environnement `$HOME` évite d'écrire ton nom d'utilisateur « en dur ».
- **Le nom du projet** est récupéré avec le paramètre `$1`, puis rangé dans une variable au nom plus parlant.
- **`mkdir -p`** crée le dossier du projet, ainsi que le dossier `~/Projets` s'il n'existe pas encore.
- **La redirection `>`** envoie le texte affiché par `echo` dans un fichier au lieu du terminal : c'est ce qui permet de créer des fichiers préremplis.
- **Les guillemets doubles** autour des chemins laissent Bash remplacer les variables par leur valeur. Le shebang, lui, est écrit entre **guillemets simples** pour être recopié tel quel dans le fichier.
- **`chmod +x`** donne le droit d'exécution au script créé.

### Pour appeler le script par son nom

Dans l'exemple du challenge, le script est appelé avec `create-project.sh SuperScript`, sans chemin. Pour obtenir ce résultat, donne-lui le droit d'exécution et place-le dans un dossier présent dans ton `PATH` :

```bash
chmod +x create-project.sh
PATH=$PATH:/home/wilder/bash-scripts/
create-project.sh SuperScript
```

Tu peux ensuite comparer le résultat avec l'exemple du challenge :

```bash
ls -lh ~/Projets/SuperScript/
cat ~/Projets/SuperScript/SuperScript.sh
cat ~/Projets/SuperScript/README.md
```
