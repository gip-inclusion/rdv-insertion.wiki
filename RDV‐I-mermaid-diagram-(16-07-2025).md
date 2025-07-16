```mermaid
erDiagram
    %% Core User Management
    users {
        bigint id PK
        string uid
        bigint rdv_solidarites_user_id
        string affiliation_number
        string role "ENUM: demandeur, conjoint"
        string title "ENUM: monsieur, madame"
        string department_internal_id
        string first_name
        string last_name
        string address
        string phone_number
        string email
        date birth_date
        date rights_opening_date
        string birth_name
        datetime deleted_at
        string nir
        string france_travail_id
        string created_through
        string created_from_structure_type
        bigint created_from_structure_id
    }

    agents {
        bigint id PK
        string email
        bigint rdv_solidarites_agent_id
        string first_name
        string last_name
        boolean super_admin
        datetime last_sign_in_at
        datetime cgu_accepted_at
        string crisp_token
    }

    departments {
        bigint id PK
        string name
        string number
        string capital
        string region
        string pronoun
        string email
        string phone_number
        boolean display_in_stats
        boolean parcours_enabled
        boolean disable_ft_webhooks
    }

    organisations {
        bigint id PK
        string name
        string phone_number
        string email
        bigint rdv_solidarites_organisation_id
        bigint department_id FK
        string slug
        string safir_code
        string organisation_type "ENUM: conseil_departemental, delegataire_rsa, france_travail, siae, autre"
        datetime archived_at
        boolean display_in_stats
    }

    agent_roles {
        bigint id PK
        string access_level "ENUM: basic, admin"
        bigint agent_id FK
        bigint organisation_id FK
        bigint rdv_solidarites_agent_role_id
        boolean authorized_to_export_csv
    }

    %% Follow-up System
    follow_ups {
        bigint id PK
        string status
        bigint user_id FK
        bigint motif_category_id FK
        datetime closed_at
    }

    motif_categories {
        bigint id PK
        string short_name
        string name
        bigint rdv_solidarites_motif_category_id
        bigint template_id FK
        string motif_category_type "ENUM: autre, siae, rsa_orientation, rsa_accompagnement"
    }

    templates {
        bigint id PK
        string model "ENUM: standard, atelier, phone_platform, short, atelier_enfants_ados"
        string rdv_title
        string rdv_title_by_phone
        string rdv_purpose
        string user_designation
        string rdv_subject
        boolean display_mandatory_warning
        text custom_sentence
        text punishable_warning
    }

    %% RDV System
    rdvs {
        bigint id PK
        bigint rdv_solidarites_rdv_id
        datetime starts_at
        integer duration_in_min
        datetime cancelled_at
        string uuid
        string address
        string created_by "ENUM: agent, user, file_attente, prescripteur"
        string status
        bigint organisation_id FK
        text context
        bigint motif_id FK
        bigint lieu_id FK
        integer users_count
        integer max_participants_count
    }

    motifs {
        bigint id PK
        bigint rdv_solidarites_motif_id
        string name
        boolean reservable_online
        datetime deleted_at
        bigint rdv_solidarites_service_id
        boolean collectif
        string location_type "ENUM: public_office, phone, home"
        bigint organisation_id FK
        boolean follow_up
        bigint motif_category_id FK
        text instruction_for_rdv
    }

    participations {
        bigint id PK
        bigint user_id FK
        bigint rdv_id FK
        string status
        bigint rdv_solidarites_participation_id
        bigint follow_up_id FK
        boolean convocable
        string france_travail_id
        boolean created_by_agent_prescripteur
        string created_by_type "ENUM: Agent, User, Prescripteur"
        bigint rdv_solidarites_created_by_id
    }

    lieux {
        bigint id PK
        bigint rdv_solidarites_lieu_id
        string name
        string address
        string phone_number
        bigint organisation_id FK
    }

    %% Invitation System
    invitations {
        bigint id PK
        string format "ENUM: sms, email, postal"
        string link
        string rdv_solidarites_token
        bigint user_id FK
        boolean clicked
        string help_phone_number
        bigint department_id FK
        bigint rdv_solidarites_lieu_id
        bigint follow_up_id FK
        datetime expires_at
        string uuid
        boolean rdv_with_referents
        string trigger "ENUM: manual, reminder, periodic"
        string delivery_status
        string sms_provider
    }

    invitations_organisations {
        bigint organisation_id FK
        bigint invitation_id FK
    }

    %% Configuration System
    category_configurations {
        bigint id PK
        string[] invitation_formats
        boolean convene_user
        integer number_of_days_before_invitations_expire
        boolean invite_to_user_organisations_only
        boolean rdv_with_referents
        bigint motif_category_id FK
        bigint file_configuration_id FK
        bigint organisation_id FK
        string template_rdv_title_override
        integer number_of_days_between_periodic_invites
        integer day_of_the_month_periodic_invites
        integer position
        integer department_position
        string phone_number
        string email_to_notify_no_available_slots
        string email_to_notify_rdv_changes
    }

    file_configurations {
        bigint id PK
        string sheet_name
        string title_column
        string first_name_column
        string last_name_column
        string role_column
        string email_column
        string phone_number_column
        string birth_date_column
        string birth_name_column
        string address_first_field_column
        string affiliation_number_column
        string france_travail_id_column
        string nir_column
        string department_internal_id_column
        string rights_opening_date_column
        string organisation_search_terms_column
        string referent_email_column
        string tags_column
    }

    %% Orientation System  
    user_orientations {
        bigint id PK
        bigint user_id FK
        bigint organisation_id FK
        bigint agent_id FK
        date starts_at
        date ends_at
        bigint orientation_type_id FK
    }

    orientation_types {
        bigint id PK
        string casf_category "ENUM: social, pro, socio_pro"
        string name
        bigint department_id FK
    }

    %% Archive and Tags
    archives {
        bigint id PK
        bigint user_id FK
        string archiving_reason
        bigint organisation_id FK
    }

    tags {
        bigint id PK
        string value
    }

    tag_users {
        bigint tag_id FK
        bigint user_id FK
    }

    tag_organisations {
        bigint tag_id FK
        bigint organisation_id FK
    }

    %% File Upload System
    user_list_uploads {
        uuid id PK
        string file_name
        bigint category_configuration_id FK
        string structure_type
        bigint structure_id
        bigint agent_id FK
    }

    user_list_upload_user_rows {
        uuid id PK
        string first_name
        string last_name
        string email
        string phone_number
        bigint matching_user_id FK
        uuid user_list_upload_id FK
        boolean selected_for_invitation
        boolean selected_for_user_save
    }

    %% Core Relationships
    departments ||--o{ organisations : contains
    organisations ||--o{ agent_roles : employs
    organisations ||--o{ motifs : offers
    organisations ||--o{ rdvs : hosts
    organisations ||--o{ lieux : has_locations
    organisations ||--o{ category_configurations : configures
    organisations ||--o{ user_orientations : provides_orientation

    agents ||--o{ agent_roles : has_roles
    agents ||--o{ user_orientations : manages_orientation
    agents ||--o{ user_list_uploads : creates_uploads

    users ||--o{ follow_ups : has_followup
    users ||--o{ invitations : receives_invitation
    users ||--o{ participations : joins_rdv
    users ||--o{ user_orientations : gets_oriented
    users ||--o{ archives : gets_archived
    users ||--o{ tag_users : has_tags

    motif_categories ||--o{ follow_ups : tracks_followup
    motif_categories ||--o{ motifs : contains_motif
    motif_categories ||--o{ category_configurations : has_config
    motif_categories }o--|| templates : uses_template

    follow_ups ||--o{ invitations : generates_invitation
    follow_ups ||--o{ participations : tracks_participation
    follow_ups }o--|| motif_categories : belongs_to_category
    follow_ups }o--|| users : follows_user

    rdvs ||--o{ participations : includes_participation
    rdvs }o--|| motifs : scheduled_for
    rdvs }o--|| organisations : hosted_by
    rdvs }o--|| lieux : located_at

    invitations }o--|| users : sent_to_user
    invitations }o--|| follow_ups : for_followup
    invitations }o--|| departments : sent_from

    participations }o--|| users : involves_user
    participations }o--|| rdvs : for_rdv
    participations }o--|| follow_ups : part_of_followup

    category_configurations }o--|| motif_categories : configures_category
    category_configurations }o--|| file_configurations : uses_file_config
    category_configurations }o--|| organisations : belongs_to_org
    category_configurations ||--o{ user_list_uploads : processes_upload

    user_list_uploads ||--o{ user_list_upload_user_rows : contains_rows
    user_list_upload_user_rows }o--|| users : matches_user

    user_orientations }o--|| users : orients_user
    user_orientations }o--|| organisations : to_organisation
    user_orientations }o--|| agents : managed_by_agent
    user_orientations }o--|| orientation_types : has_type

    orientation_types }o--|| departments : defined_by_dept

    tags ||--o{ tag_users : applied_to_user
    tags ||--o{ tag_organisations : applied_to_org

    invitations_organisations }o--|| invitations : links_invitation
    invitations_organisations }o--|| organisations : targets_org

    tag_users }o--|| tags : uses_tag
    tag_users }o--|| users : tags_user
    
    tag_organisations }o--|| tags : uses_tag
    tag_organisations }o--|| organisations : tags_org
```