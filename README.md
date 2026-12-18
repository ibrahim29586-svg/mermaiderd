erDiagram
    CAPTURE_SESSION ||--o{ FLOW_RECORD : "generates"
    FLOW_RECORD ||--o{ DETECTION : "triggers"
    DETECTION }o--o| INCIDENT : "escalates_to"

    ASSET }o--o{ INCIDENT : "targets"
    ASSET }o--o| INCIDENT : "provides_context_for"

    ADMINISTRATOR ||--o{ INCIDENT : "manages"
    ADMINISTRATOR ||--o{ RESPONSE_ACTION : "executes"
    ADMINISTRATOR |o--o{ AUDIT_LOG : "records"

    INCIDENT ||--o{ RESPONSE_ACTION : "prompts"
    INCIDENT ||--o{ AUDIT_LOG : "logs"
    INCIDENT ||--o{ RISK_ASSESSMENT : "evaluated_by"

    CAPTURE_SESSION {
        string session_id "Key"
        string interface
        string status
        datetime started_at
        datetime stopped_at
    }

    FLOW_RECORD {
        string flow_id "Key"
        string five_tuple
        string metrics
    }

    DETECTION {
        string detection_id "Key"
        string class
        float confidence
        datetime timestamp
    }

    ASSET {
        string asset_id "Key"
        string ip_address
        string mac_address
        string importance
        boolean allow_listed
    }

    ADMINISTRATOR {
        string admin_id "Key"
        string username
        string password_hash
    }

    INCIDENT {
        string incident_id "Key"
        string status
        datetime created_at
        string summary
    }

    RESPONSE_ACTION {
        string action_id "Key"
        string type
        string target
        datetime expiry
    }

    AUDIT_LOG {
        string event_id "Key"
        string event_type
        datetime timestamp
    }

    RISK_ASSESSMENT {
        string risk_id "Key"
        float score
        string factor_snapshot
    }
