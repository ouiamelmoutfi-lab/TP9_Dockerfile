# Lab 9 — Création d’images avec Dockerfile et Podman

Copie de consultation du [projet publié](https://github.com/KOSYSH/docker-lab). Les captures proviennent de la démonstration de ce projet.

## Préparation de l’application

**Figure 01 — Projet Docker dans le terminal VS Code.** Podman est disponible et le dossier `docker-lab` contient les fichiers de l’exercice.

![Projet Docker dans le terminal VS Code](captures/01-prerequis.png)

**Figure 02 — Application Flask dans VS Code.** L’application définit la page d'accueil et la route `/health`. Le serveur écoute sur le port 5000.

![Application Flask dans VS Code](captures/02-application.png)

**Figure 03 — Dépendances Python.** Le projet utilise Flask dans la version 2.3.0.

![Dépendances Python](captures/03-requirements.png)

## Création de l’image

**Figure 04 — Premier Dockerfile dans VS Code.** Le Dockerfile prépare l’environnement Python, installe les dépendances et définit le lancement de l’application.

![Premier Dockerfile dans VS Code](captures/04-dockerfile.png)

**Figure 05 — Construction de la première image.** Podman exécute les instructions du Dockerfile et crée l’image `ma-application:1.0`.

![Construction de la première image](captures/05-premier-build.png)

**Figure 06 — Liste des images de l’application.** L’image construite apparaît avec son identifiant, son tag et sa taille.

![Liste des images de l’application](captures/06-image.png)

**Figure 07 — Ajout du tag stable.** Les tags `1.0` et `stable` désignent la même image.

![Ajout du tag stable](captures/07-tag.png)

**Figure 08 — Suppression du tag stable.** Le tag stable est supprimé et l’image 1.0 reste disponible.

![Suppression du tag stable](captures/08-tag-supprime.png)

## Lancement et vérification

**Figure 09 — Lancement du conteneur.** L’application est lancée en arrière-plan avec le port 8080 associé au port 5000.

![Lancement du conteneur](captures/09-conteneur-v1.png)

**Figure 10 — État du conteneur et mapping.** Le conteneur est actif et son port est publié.

![État du conteneur et mapping](captures/10-verification.png)

**Figure 11 — Première page Flask dans Chrome.** La page d'accueil affiche le message et la version de l’application.

![Première page Flask dans Chrome](captures/11-accueil.png)

**Figure 12 — Route de santé dans Chrome.** La route `/health` renvoie OK.

![Route de santé dans Chrome](captures/12-health.png)

**Figure 13 — Logs de Flask.** Les logs affichent le démarrage du serveur et les requêtes reçues.

![Logs de Flask](captures/13-logs.png)

**Figure 14 — Arrêt du conteneur.** Le conteneur est arrêté.

![Arrêt du conteneur](captures/14-arret.png)

**Figure 15 — Suppression du conteneur.** Le conteneur arrêté est supprimé.

![Suppression du conteneur](captures/15-suppression.png)

## Modification et cache

**Figure 16 — Message modifié dans VS Code.** Le message d’accueil devient « Hello, Docker Optimisé! ».

![Message modifié dans VS Code](captures/16-app-modifiee.png)

**Figure 17 — Reconstruction avec le cache.** Podman réutilise les couches existantes des dépendances et reconstruit le code modifié.

![Reconstruction avec le cache](captures/17-cache.png)

**Figure 18 — Lancement de l’image 1.1.** Un nouveau conteneur est créé à partir de l’image 1.1.

![Lancement de l’image 1.1](captures/18-conteneur-v2.png)

**Figure 19 — Nouvelle version dans Chrome.** La page affiche le message modifié.

![Nouvelle version dans Chrome](captures/19-accueil-v2.png)

**Figure 20 — Construction sans cache.** L’option `--no-cache` reconstruit toutes les couches de l’image 1.2.

![Construction sans cache](captures/20-sans-cache.png)

## Fichier .dockerignore

**Figure 21 — Fichiers copiés avant exclusion.** L'image 1.2 contient les fichiers du contexte de construction.

![Fichiers copiés avant exclusion](captures/21-contexte-avant.png)

**Figure 22 — Fichier .dockerignore dans VS Code.** Le fichier exclut les éléments inutiles, dont les captures de documentation.

![Fichier .dockerignore dans VS Code](captures/22-dockerignore.png)

**Figure 23 — Construction avec .dockerignore.** L’image 1.3 est reconstruite avec les exclusions.

![Construction avec .dockerignore](captures/23-build-ignore.png)

**Figure 24 — Fichiers copiés après exclusion.** Le répertoire de l’application contient les fichiers nécessaires à son exécution.

![Fichiers copiés après exclusion](captures/24-contexte-apres.png)

**Figure 25 — Comparaison de l’espace occupé dans /app.** Le contenu copié dans le répertoire /app passe de 906 à 390 octets.

![Comparaison de l’espace occupé dans /app](captures/25-comparaison-contexte.png)

## Optimisation de l’image

**Figure 26 — Dockerfile optimisé dans VS Code.** Le Dockerfile utilise l’image Python slim et nettoie le cache de pip après l’installation.

![Dockerfile optimisé dans VS Code](captures/26-dockerfile-optimise.png)

**Figure 27 — Construction de l’image optimisée.** La construction de l’image 1.4 se termine avec succès.

![Construction de l’image optimisée](captures/27-build-optimise.png)

**Figure 28 — Comparaison des images.** Les cinq versions affichent une taille de 146 Mo.

![Comparaison des images](captures/28-images-finales.png)

**Figure 29 — Historique des couches.** L’historique permet de voir la taille des couches de l’image optimisée.

![Historique des couches](captures/29-couches.png)

**Figure 30 — Conteneur final.** Le conteneur final fonctionne à partir de l’image 1.4.

![Conteneur final](captures/30-conteneur-final.png)

**Figure 31 — Page finale dans Chrome.** L’application optimisée répond sur le port 8080.

![Page finale dans Chrome](captures/31-accueil-final.png)

**Figure 32 — Route de santé finale.** La route de santé renvoie toujours OK.

![Route de santé finale](captures/32-health-final.png)
