* Le 28 août 2023, on a déployé la fonctionnalité qui permettait de récupérer des usagers créés sur rdvsp: https://github.com/gip-inclusion/rdv-insertion/pull/1301
* Le 28 septembre 2023, on déploie l'ajout du lien entre agents et rdvs côté rdvi: https://github.com/gip-inclusion/rdv-insertion/pull/1405
* Le 29 septembre 2023, suite à cet ajout, on envoie des webhooks pour tous les rdvs concernés par rdvi (orga rdvi + catégorie de motif lié)=> cela a fait qu'il y a beaucoup d'usagers qui n'étaient pas présents sur rdvi qui ont été importés 
* Le 3 octobre 2023, on se rend compte que cet ajout a créé des incohérences sur l'UI pour nos utilisateurs: ils ne comprennent pas pourquoi ces usagers apparaissent en haut de liste avec une date de création récente (à l'époque les usagers étaient triés par date de création et celle-ci apparaissait sur la page index) alors que ce sont des usagers anciens sur rdvsp. Discussion associée: https://mattermost.incubateur.net/betagouv/pl/w54nafszcj8xxjgchz6y58uqfh
* Le 3 octobre 2023, on décide de modifier alors les dates de création et de rdv de tous les usagers et rdvs importés le 29 septembre 2023 en les remplaçant par leur date de création sur rdvsp 

=> **cela a créé des incohérences !**

Notamment: 

* Des usagers sont taggés comme étant créés via `rdv_solidarites_webhook` alors que leur date de création est antérieure à la fonctionnalité de rapatriement de ces usagers (28 août 2023)
* Certains usagers ont des dates de création antérieure au début de rdv-insertion 😬 

Deux solutions s'offrent alors à nous: 

* Laisser comme c'est. L'inconvénient est d'avoir des incohérences comme cités au-dessus 
* mettre à jour les dates de création pour ces users et pour ces rdvs au 29/09/2023 (leur vraie date de création dans rdv-i). Cela devrait avoir des conséquences sur nos statistiques.


Pour information je mets les fichiers contenant les ids des usagers et des rdvs pour lesquels on a changé les dates
[user_ids.csv](https://github.com/user-attachments/files/17132360/user_ids.csv)
[rdv_ids.csv](https://github.com/user-attachments/files/17132363/rdv_ids.csv)
