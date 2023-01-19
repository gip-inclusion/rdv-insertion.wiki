# Sur RDV-Solidarités : 
Il faut ajouter la catégorie du nouveau motif RSA dans l'enum ainsi que le fichier de localisation.

Prendre exemple sur ces PR : 
- https://github.com/betagouv/rdv-solidarites.fr/pull/3049
- https://github.com/betagouv/rdv-solidarites.fr/pull/3265

# Coté RDV-Insertion : 
Il faut ajouter la nouvelle catégorie de motif dans les enums (`CATEGORIES_ENUM` & `CHRONOLOGICALLY_SORTED_CATEGORIES`) du model `motif` et dans les fichiers de localisation.
Exemple dans ce commit : 
https://github.com/betagouv/rdv-insertion/pull/747/commits/11d27dd400e82974e08b087300b175b27d30e3d9

## Configuration avancée des contextes
Par défaut, le nouveau contexte va utiliser des vues pour les invitations et les lettres (`regular_invitation.html.erb` et `regular_invitation_reminder.html.erb`) et des méthodes pour les sms (`regular_invitation_content` & `regular_invitation_reminder_content`).*

Dans les vues et les méthodes il y a des paramètres modifiables en fonction des contextes que l'on retrouve dans le yml : `applicant_messages.yml`
Exemple d'ajout d'un nouveau paramètre dans ce yml (`applicant_designation`) dans cette PR :
https://github.com/betagouv/rdv-insertion/pull/747 avec ce commit https://github.com/betagouv/rdv-insertion/pull/771/commits/9763fe8611de85c6fed0b4d712edc87e326033b3

On a la possibilité de surcharger le template par défaut pour une catégorie de contexte.
Prendre exemple sur la catégorie `rsa_insertion_offer` qui utilise des vues dédiées et des méthodes spécifique pour les emails et les lettres (`invitation_for_rsa_insertion_offer.html.erb`) et pour les sms (`content_for_rsa_insertion_offer`).

Lignes concernées* : 

- Pour les lettres : 
https://github.com/betagouv/rdv-insertion/blob/ae2d25717e182413f47264bbac4928ec67494f39/app/services/invitations/generate_letter.rb#L75
- Pour les mails : 
https://github.com/betagouv/rdv-insertion/blob/ae2d25717e182413f47264bbac4928ec67494f39/app/services/invitations/send_email.rb#L28
https://github.com/betagouv/rdv-insertion/blob/ae2d25717e182413f47264bbac4928ec67494f39/app/services/invitations/send_email.rb#L36
- Pour les SMS : 
https://github.com/betagouv/rdv-insertion/blob/ae2d25717e182413f47264bbac4928ec67494f39/app/services/invitations/send_sms.rb#L29
https://github.com/betagouv/rdv-insertion/blob/ae2d25717e182413f47264bbac4928ec67494f39/app/services/invitations/send_sms.rb#L36