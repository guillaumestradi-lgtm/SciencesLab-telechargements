# SciencesLab-telechargements

Téléchargements officiels de SciencesLab pour Windows 64 bits et macOS.

## Synchronisation automatique des exécutables

Le workflow **Synchroniser les exécutables depuis Cloudflare R2** vérifie les archives toutes les quatre heures. Après deux contrôles consécutifs confirmant un lot stable, il vérifie les trois ZIP, calcule leurs empreintes SHA-256, puis crée une nouvelle GitHub Release si les trois archives ont changé. La publication n’est marquée comme dernière version qu’après vérification des fichiers téléversés.

Le workflow ne construit pas les applications : il publie sur GitHub les archives déjà construites et téléversées dans Cloudflare R2. Il ne nécessite aucun secret GitHub supplémentaire.
