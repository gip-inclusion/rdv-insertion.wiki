Welcome to the rdv-insertion wiki!




## Côté RDV-S
- [ ] Créer ou vérifier l'existence d'un `Territory` sur RDVS - équivalent d'un département
  - [ ] Nom
  - [ ] Numéro
  - [ ] Vérifier que `enable_motif_categories_field` est à `true`
- [ ] Créer une `Organisation`
  - [ ] Nom
  - [ ] Numéro de téléphone
  - [ ] La lier au `Territory`correspondant
- [ ] Créer un `WebhookEndpoint` pour l'organisation
  - [ ] subscriptions: ["rdv", "user", "user_profile", "organisation", "motif", "lieu", "agent", "agent_role", "referent_assignation"]
  - [ ] target_url: "https://www.rdv-insertion.fr/rdv_solidarites_webhooks"
  - [ ] secret: équivaut au `RDV_SOLIDARITES_SECRET` sur scalingo ; variable en fonction de l'environnement concerné
  - [ ] Si l'organisation a déjà des agents, motifs ou lieux de configurés, on peut appeler la méthode `WebhookEndpoint#trigger_for_all_subscribed_resources` une fois l'orga créée sur RDV-I pour synchroniser toutes les ressources existantes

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

    Le format privilégie est le svg ; ensuite, dans l'ordre, le png puis le jpg  
    _Des logos personnalisés par organisation peuvent également être ajoutés. Dans ce cas-là, ils seront prioritaires sur le logo du département dans les invitations. Le nom du fichier doit correspondre au nom de l'organisation parameterizé pour que le fichier soit détecté._
- [ ] Créer une `Organisation`
  - [ ] Nom
  - [ ] `rdv_solidarites_organisation_id`: ID de l'organisation correspondante sur RDV-S
  - [ ] La lier au `Department` correspondant sur RDV-I
- [ ] Créer une `Configuration` : une configuration peut servir à plusieurs organisations ; une organisation peut avoir plusieurs configurations
  - [ ] `sheet_name`: Nom de l'onglet Excel à prendre en compte pour l'upload (si aucun onglet avec ce nom est trouvé, c'est le premier onglet du classeur qui est pris en compte)
  - [ ] `column_names`: un hash permettant de mapper les noms des colonnes utilisées par l'organisation et les noms des colonnes du modèle `Applicant`. Ce hash est divisé en deux sous-hash : `required` et `optional`. Si des colonnes placées dans le hash `required` sont absentes de la feuille importée, l'import sera rejeté par RDV-I
  - [ ] `convene_applicant`: par défault, `false`. Option à activer si les bénéficiaires sont convoqués plutôt qu'invités à prendre rendez-vous eux-mêmes
  - [ ] `invitation_formats`: array précisant les formats d'invitations ouverts pour l'organisation.

    _Valeur par défaut_ : `["sms", "email", "postal"]`   
  
  - [ ] `motif_category`: une configuration correspond à un contexte d'invitation.

    _Valeur par défaut_ : `"rsa_orientation"`  
    _Valeurs possibles_ : 
    * `"rsa_orientation"` (RSA orientation)
    * `"rsa_accompagnement"` (RSA accompagnement)
    * `"rsa_orientation_on_phone_platform"` (RSA orientation sur plateforme téléphonique)
    * `"rsa_cer_signature"` (RSA signature CER)
    * `"rsa_insertion_offer"` (RSA offre insertion pro)
    * `"rsa_follow_up"` (RSA suivi)  
    * `"rsa_atelier_collectif_mandatory"`(RSA atelier collectif obligatoire)
  - [ ] `number_of_days_to_accept_invitation` : durée de validité de l'invitation communiquée au bénéficiaire (apparaît dans les sms/mails/courriers)

    _Valeur par défaut_ : 3 
  - [ ] `number_of_days_before_action_required`: durée de validité réelle des invitations ; détermine les bénéficiaires figurant dans le scope "Intervention nécessaire", sur la page `index`

    _Valeur par défaut_ : 10 

- [ ] Créer un record de `MessagesConfiguration` (_si l'organisation utilise les courriers ou veut personnaliser l'émetteur du SMS_) : 
  - [ ] `direction_names`: array ; chaque élément de l'array correspond à une ligne dans l'en-tête de l'organisation en haut à gauche du courrier. Par exemple: `["Direction générale des services départementaux", "Direction de l'insertion et du retour à l'emploi", "Service orientation et accompagnement vers l'emploi"]`
  - [ ] `sender_city`: le pdf précisera que le courrier est envoyé depuis cette ville. 

    Si cette valeur est nil, c'est la capitale du département qui sera utilisée.
  - [ ] `letter_sender_name`: permet de changer, dans le corps du texte, le nom de l'émetteur du courrier dans la phrase suivante: 

    `Pour faciliter votre prise de rendez-vous, <%= sender_name %> a mis en place une plateforme vous permettant de prendre rendez-vous vous-même.`.  
    Si cet attribut est nil, la formulation utilisée est "le Conseil départemental".  
    Exemple de valeur personnalisée : `"le Pôle RSA de la ville de Pantin"`
  - [ ] `sms_sender_name`: permet de changer le nom de l’émetteur du SMS. Ne doit pas dépasser 11 caractères, uniquement des chiffres et des lettres (pas d'espace)

    Si cet attribut est nil ou qu'une organisation n'a pas d'`InvitationParameters` liée, la valeur dépendra du numéro du département (par exemple: `"Dept93"`)
    Exemple de valeur personnalisée: `"PoleRSA"`
  - [ ] `signature_lines`: array ; chaque élément de l'array correspond à une ligne de signature.

    Si cet attribut est nil, la valeur dépendra du nom du département (par exemple: `"Le département de la Seine-Saint-Denis"`)
    Exemple de valeur personnalisée: `["Pour le Président du Conseil départemental et par délégation,", "XXX XXX, responsable du Pôle RSA"]`
  - [ ] `help_address`: permet d'ajouter une adresse physique à laquelle le bénéficiaire peut se rendre pour obtenir de l'aide/prendre rendez-vous.

    Si cet attribut est nil, la phrase relative à l'aide ne mentionnera qu'un numéro de téléphone.
    Phrase par défaut: `Si vous rencontrez une difficulté pour accéder à internet, veuillez téléphoner dès réception de ce courrier au 01 01 01 01 01.`
    Exemple de valeur personnalisée : `"à la Maison de l'Emploi de Pantin au 7-9 Rue de la Liberté, 93500 Pantin"`
    Phrase si une `help_address` est configurée:
    `Si vous rencontrez une difficulté pour accéder à internet, veuillez téléphoner dès réception de ce courrier au 01 01 01 01 01 ou vous rendre à la Maison de l'Emploi de Pantin au 7-9 Rue de la Liberté, 93500 Pantin.`
  - [ ] `display_europe_logos`: permet d'activer l'affichage du logo européen sur les courriers, en bas de page aux côtés des logos du département et de rdv-insertion.

    Valeur par défaut, `false`.