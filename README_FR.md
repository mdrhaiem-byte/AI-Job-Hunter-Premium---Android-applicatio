# AI JOB HUNTER — Android (base installable)

Cette archive contient le projet Android Studio/Gradle qui enveloppe l'interface Premium V2 existante dans une vraie application Android (WebView locale). Elle conserve le thème bleu nuit, argent et cyan.

## Générer le fichier APK avec GitHub depuis un téléphone
1. Décompressez cette archive sur votre téléphone ou importez directement le ZIP dans un nouveau dépôt GitHub.
2. Sur GitHub, créez un dépôt nommé `AI-JOB-HUNTER` et ajoutez tous les fichiers de cette archive en conservant les dossiers.
3. Ouvrez l'onglet **Actions** du dépôt. Autorisez les GitHub Actions si GitHub le demande.
4. Le workflow **Build Android APK** se lance après l'envoi des fichiers. Vous pouvez aussi le lancer via **Actions → Build Android APK → Run workflow**.
5. Quand le workflow est vert, ouvrez son exécution, descendez à **Artifacts** et téléchargez `AI-JOB-HUNTER-debug-APK`.
6. Décompressez l'artefact téléchargé puis installez `app-debug.apk` sur votre Samsung Galaxy A16. Android peut demander d'autoriser l'installation depuis cette source.

## État réel de cette version
- Inclus : projet Android, icône/nom d'application système, interface Premium V2 embarquée localement, compilation APK automatisée par GitHub Actions.
- Pas encore inclus : collecte exhaustive des offres de tous les sites, moteur IA de lecture/notation du CV, connecteurs Gmail/LinkedIn/Google Calendar, candidatures automatiques, prise de rendez-vous et notifications serveur. L'interface HTML d'origine les décrit comme des fonctions à connecter ; les exemples d'offres sont des démonstrations.
- Le dépôt est une base Android compilable, pas encore un agent autonome opérationnel. Il faudra ajouter un serveur sécurisé, les sources/API autorisées et les connexions de comptes avant de pouvoir automatiser les candidatures.

Ne mettez jamais vos mots de passe Gmail, LinkedIn ou de sites d'emploi dans le code GitHub. Les connexions devront passer par OAuth et des secrets sécurisés.
