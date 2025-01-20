---
title: ER-Diagramm
---
## Stand: 13.01.2025

```mermaid
erDiagram
    CATEGORIES {
        string name
    }
    COURSE_MODULES {
        string name
        text description
    }
    EXPERTS {
        string salutation
        string title
        string first_name
        string last_name
        string nationality
        string phone_number
        string email
        string location
        string availability
        text china_experience
        string institution
        text cooperation_opportunity
        text remarks
        string remark_travel_willingness
        string extra_category
        integer hourly_rate
        integer daily_rate
        boolean institution_association
        string[] teaching_languages
        string[] communication_languages
        string[] travel_willingnesses
    }
    ONE_TIME_LINKS {
        string token
        boolean used
        datetime expires_at
    }
    PROJECTS {
        string project_name
        string main_topics
        date start_date
        date end_date
        string project_type
        string client
        string location
        string city
    }
    USERS {
        string email
        string encrypted_password
        string reset_password_token
        datetime reset_password_sent_at
        datetime remember_created_at
        integer role
        boolean initiated
        bigint expert_id
    }

        %% Relationships
    CATEGORIES }|--o{ EXPERTS : has_selected
    COURSE_MODULES }o--o{ EXPERTS : has_selected
    EXPERTS }o--o{ PROJECTS : is_assigned_to
    EXPERTS |o--o| USERS : "is"
```

## Stand: 17.12.2024

```mermaid
erDiagram
    categories {
        string name
    }

    course_modules {
        string name
        text description
    }

    experts {
        string salutation
        string title
        string first_name
        string last_name
        string nationality
        string phone_number
        string email
        string location
        string communication_language
        string teaching_language
        string travel_willingness
        string availability
        text china_experience
        string institution
        text cooperation_opportunity
        text remarks
        string remark_travel_willingness
        string extra_category
        integer hourly_rate
        integer daily_rate
        boolean institution_association
    }

    one_time_links {
        string token
        boolean used
        datetime expires_at
    }

    projects {
        string project_name
        string main_topics
        date start_date
        date end_date
        string project_type
        string client
        string location
        string city
    }

    users {
        string email
        string encrypted_password
        string reset_password_token
        datetime reset_password_sent_at
        datetime remember_created_at
        integer role
        boolean initiated
    }

    %% Relationships
    categories }|--o{ experts : has_selected
    course_modules }o--o{ experts : has_selected
    experts }o--o{ projects : is_assigned_to
    experts |o--o| users : "is"
```