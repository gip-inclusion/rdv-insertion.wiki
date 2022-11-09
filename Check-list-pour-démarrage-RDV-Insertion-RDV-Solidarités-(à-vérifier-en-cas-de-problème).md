## Quelle architecture ? (une ou plusieurs organisations)
- **Plusieurs orgas si**:
	- il y a plusieurs numéros de téléphone de contact
	- les listes par territoire doivent être indépendantes (pour ne pas donner accès à des données non nécessaires)
	- il y a un fichier des nouveaux entrants par territoire
		- ou il y a un seul fichier pour le département et nous connaissons la répartition géographique par territoire

- **Une seule orga si**:
	- il n'y a qu'un numéro de téléphone de contact (par exemple, le standard du département)
	- il y a un seul fichier des nouveaux entrants pour le département

## A checker dans la configuration RDV-Solidarités en cas de problème
- Organisation
	- téléphone obligatoire
- Motif
	- vérifier que le contexte est le bon
	- vérifier que le motif est ouvert à la réservation en ligne
- Plages d'ouvertures
	- vérifier que la durée d'une plage est supérieure à la durée du motif
- Organisation territoriale
	- vérifier que les contextes sont "activés"
- Agent:
	- vérifier que l'agent n'est pas dans la liste noire si il ne reçoit pas les invitations
	- vérifier que tous les gens appartiennent tous au même service

## A checker dans la configuration RDV-Insertion en cas de problème
- vérifier que le fichier utilisé est bien celui que nous avons transmis à Amine & Quentin
- en cas de bug sur le fichier "données de contact":
	- vérifier que le format du numéro d'allocataire est bien le même que le format du fichier "données de contact" 

## Formaliser une date de démarrage