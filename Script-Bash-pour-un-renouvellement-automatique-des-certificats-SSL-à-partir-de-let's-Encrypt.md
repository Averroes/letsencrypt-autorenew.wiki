Script Bash pour un renouvellement automatique des certificats SSL à partir de let's Encrypt
Comme vous le savez les certificats sont valides 3 mois et il faut les renouveler

Voilà une manière de faire celà.

1) Personnaliser le fichier PathToLetsencrypt/letsencrypt/cli.ini avec vos paramètres

2) Editez le script en ajoutant les noms de domaines que vous voudrez renouveller /PathToLetsencrypt/letsencrypt/cron.sh

3) N'oubliez pas de rendre le script executable chmod +x /PathToLetsencrypt/letsencrypt/cron.sh

4) Exemple Cron: Every month 1 1 1 * * /PathToLetsencrypt/letsencrypt/cron.sh >> /PathToLetsencrypt/letsencrypt/cron.log