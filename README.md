# TP Git — Ingénierie logicielle

## 1. Présentation

Ce dépôt contient le travail réalisé dans le cadre du TP **Git pour l’ingénierie logicielle : commits atomiques, historique, GitHub, branches et merge**.

L'objectif est d'apprendre à utiliser Git pour suivre les modifications d'un projet, enregistrer des versions et collaborer à l'aide de GitHub.

## 2. Environnement utilisé

- Git
- Git Bash
- GitHub
- Java (pour l'exercice sur les branches)

## 3. Les trois zones de Git

Git utilise trois zones principales :

- **Working Directory** : répertoire dans lequel on modifie les fichiers.
- **Staging Area (Index)** : zone dans laquelle on prépare les modifications avec `git add`.
- **Repository** : historique des versions enregistrées avec `git commit`.

Commandes utilisées :

```bash
git status
git add nom_fichier
git diff
git diff --cached
git commit -m "Message du commit"
git log --oneline
```

## 4. Commits atomiques

Un commit atomique correspond à une modification logique et cohérente.

Dans l'exercice Java, le fichier `Test.java` a été construit progressivement avec quatre commits :

1. `Ajout méthode main`
2. `Affiche 1`
3. `Affiche 2`
4. `Affiche 3`

Chaque commit correspond à une étape précise de l'évolution du programme.

## 5. Gestion de l'historique

Quelques commandes utiles :

```bash
git log
git log --oneline
git log --graph --pretty=short
git log --all
```

Elles permettent de consulter les versions enregistrées et de visualiser l'évolution du projet.

Pour annuler une préparation sans supprimer les modifications locales :

```bash
git reset nom_fichier
```

Pour restaurer un fichier à la dernière version enregistrée :

```bash
git checkout -- nom_fichier
```

**Attention :** cette dernière commande supprime les modifications locales non enregistrées du fichier.

## 6. Branches et fusion

Une branche permet de travailler sur une évolution du projet sans modifier directement une autre branche.

Commandes principales :

```bash
git branch
git branch fr-main
git checkout fr-main
git checkout main
git merge fr-main
```

La branche `fr-main` a été utilisée pour réaliser les modifications progressives du programme Java.

La fusion avec `main` permet d'intégrer les modifications de cette branche dans `main`.

## 7. Travail avec GitHub

Le dépôt distant est configuré sous le nom `origin`.

Commandes principales :

```bash
git remote -v
git clone URL_DU_DEPOT
git push origin main
git pull origin main
```

- `clone` permet de récupérer un dépôt distant.
- `push` envoie les commits locaux vers GitHub.
- `pull` récupère les modifications du dépôt distant et les intègre dans le dépôt local.

## 8. Programme Java

Le fichier `Test.java` contient le programme suivant :

```java
public class Test {
    public static void main(String[] args) {
        System.out.println("1");
        System.out.println("2");
        System.out.println("3");
    }
}
```

Pour compiler et exécuter le programme :

```bash
javac Test.java
java Test
```

Résultat attendu :

```text
1
2
3
```

## 9. Conclusion

Ce TP permet de comprendre les bases de la gestion de versions avec Git : préparation des modifications, commits atomiques, consultation de l'historique, gestion des branches, fusion et synchronisation avec GitHub.