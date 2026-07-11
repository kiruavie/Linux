labex:project/ $ atrm 3
labex:project/ $ atq   
labex:project/ $ crontab -e
no crontab for labex - using an empty one

Select an editor.  To change later, run 'select-editor'.
  1. /usr/bin/vim.gtk3
  2. /bin/nano        <---- easiest
  3. /usr/bin/vim.basic
  4. /usr/bin/vim.tiny
  5. /usr/bin/code
  6. /bin/ed

Choose 1-6 [2]: 2
crontab: installing new crontab
labex:project/ $ ls -l ~/project/cron_log.txt   
ls: cannot access '/home/labex/project/cron_log.txt': No such file or directory
labex:project/ $ ls
cron_log.txt
labex:project/ $ ls -l ~/project/cron_log.txt
-rw-rw-r-- 1 labex labex 32 Jul 12 03:20 /home/labex/project/cron_log.txt
labex:project/ $ cat ~/project/cron_log.txt
Sun Jul 12 03:20:01 AM CST 2026
labex:project/ $ crontab -l
# Edit this file to introduce tasks to be run by cron.
# 
# Each task to run has to be defined through a single line
# indicating with different fields when the task will be run
# and what command to run for the task
# 
# To define the time you can provide concrete values for
# minute (m), hour (h), day of month (dom), month (mon),
# and day of week (dow) or use '*' in these fields (for 'any').
# 
# Notice that tasks will be started based on the cron's system
# daemon's notion of time and timezones.
# 
# Output of the crontab jobs (including errors) is sent through
# email to the user the crontab file belongs to (unless redirected).
# 
# For example, you can run a backup of all your user accounts
# at 5 a.m every week with:
# 0 5 * * 1 tar -zcf /var/backups/home.tgz /home/
# 
# For more information see the manual pages of crontab(5) and cron(8)
# 
# m h  dom mon dow   command
* * * * * date >> ~/project/cron_log.txt
labex:project/ $ crontab -r
labex:project/ $ crontab -l

Résumé
Dans cet atelier, vous avez appris à préparer un environnement Linux pour la planification de tâches en installant le paquet at et en vérifiant que les services atd et cron étaient actifs.
Vous vous êtes exercé à planifier une tâche ponctuelle pour une exécution future à l'aide de la commande at. 
Vous avez également appris à gérer ces tâches en attente en visualisant la file d'attente avec atq et en supprimant une tâche spécifique avec atrm.

De plus, vous avez exploré comment planifier des tâches récurrentes à l'aide de cron. 
Vous avez utilisé la commande crontab -e pour modifier le fichier crontab de l'utilisateur et ajouter une nouvelle tâche automatisée. 
Enfin, vous avez appris à vérifier la liste des tâches cron actuellement planifiées avec crontab -l et à supprimer toutes les tâches cron d'un utilisateur à l'aide de la commande crontab -r.
no crontab for labex
labex:project/ $ rm ~/project/cron_log.txt
labex:project/ $ 
