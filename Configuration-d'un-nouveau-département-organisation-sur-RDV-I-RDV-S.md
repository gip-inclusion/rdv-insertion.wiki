Welcome to the rdv-insertion wiki!




## Côté RDV-S
- [ ] Créer ou vérifier l'existence d'un `Territory` sur RDVS - équivalent d'un département
  - [ ] Nom
  - [ ] Numéro
  - [ ] l'option `enable_affiliation_number_field` (qui permet de voir le numéro d'allocataire sur RDVS) setté à `true`
- [ ] Créer une `Organisation`
  - [ ] Nom
  - [ ] Numéro de téléphone
  - [ ] Mail
  - [ ] Verticale égale à `rdv_insertion`
  - [ ] La lier au `Territory` correspondant
- [ ] Créer un `AgentTerritorialRole` et un `AgentRole` avec des droits d'admin pour la personne en charge de l'embarquement du département (et optionnellement pour le développeur qui prend en charge la création du territoire)

## Côté RDV-I
- [ ] Créer un `Department`
  - [ ] Nom
  - [ ] Numéro
  - [ ] Capitale
  - [ ] Nom de la région
  - [ ] Pronom (en minuscule ; par exemple, pour le Puy-de-Dôme, le pronom sera "le")
  - [ ] Si le département ne doit pas apparaître dans les stats dans un premier temps, désactiver l'option `display_in_stats` 
- [ ] Ajouter le logo et la carte du département. Les logos et carte du département peuvent être retrouvées sur Wikipédia. Les logos des organisations sont optionnels et nous sont envoyés par l'organisation le cas échéant.
Ils doivent être placés dans les dossiers `javascript/images/logos` et `javascript/images/maps` respectivement, et leur nom correspond au nom du département (ou de l'orga si c'est le logo d'une orga) en minuscule et les espaces remplacés par des `-` (équivalent de la méthode `parameterize` de `ActiveSupport`).

Le format pour le logo privilégié est le png puis le jpg  (le svg n'est plus privilégié depuis qu'on intègre le logo dans les email, mais il reste privilégie pour les cartes).
Des logos personnalisés par organisation peuvent également être ajoutés. Dans ce cas-là, ils seront prioritaires sur le logo du département dans les invitations. Le nom du fichier doit correspondre au nom de l'organisation parameterizé pour que le fichier soit détecté. Les bizdevs crée des PRs en général pour ajouter un logo

- [ ] Lier l'organisation RDVI à l'orga RDVS précédemment. Cette manipulation peut être fait depuis l'interface RDVI si l'agent est superadmin sur RDVI et admin de territoire sur le territoire en question via le bouton suivant: 

<img width="299" alt="image" src="https://github.com/betagouv/rdv-insertion/assets/7602809/d983675f-15a0-4f9c-bf8c-afee04b02090">


