The C4 models are created with https://structurizr.com/dsl

```
workspace {
    model {
        user = person "User" {
            description "An employee or admin using the system"
        }

        system = softwareSystem "Asset Management System" {
            description "System to manage assets, assignments, and tracking"
            
            frontend_container = container "Web Application (React)" {
                description "Frontend React SPA"
                technology "React"
            }
    
            backend_container = container "API Backend (FastAPI)" {
                description "Handles business logic and API"
                technology "FastAPI + Python"
                
                route_component = component "FastAPI Routes" {
                    description "Handles asset creation, updates, queries"
                    technology "FastAPI Routes"
                }
        
                auth_component = component "AuthController" {
                    description "Handles login, JWT issuance"
                    technology "PyJWT"
                }
        
                repo_component = component "Database Repositories" {
                    description "Handles CRUD operations on database models"
                    technology "Python"
                }
                
                models_component = component "SQLAlchemy Models" {
                    description "Handles DB interaction for models"
                    technology "SQLAlchemy"
                }
            }
    
            db_container = container "Database" {
                tags "Database"
                description "Stores assets, users, assignments"
                technology "SQLite"
            }
        }
        
        user -> system "Uses"
        
        user -> frontend_container "Gets Wep Pages from" "HTTPS"
        user -> backend_container "Sends API calls to" "REST/JSON"
        backend_container -> db_container "Reads from and writes to" "SQL/SQLAlchemy"

        user -> route_component "Manages assets"
        route_component -> auth_component "Handles authn and authz with"
        route_component -> repo_component "Manipulates database with"
        repo_component -> models_component "Uses database tables defined in"
        repo_component -> db_container "Persorms CRUD operations on"
    }

    views {
        systemContext system {
            include *
            autolayout lr
            title "System Context: Asset Management System"
        }

        container system {
            include *
            autolayout lr
            title "Container Diagram: Asset Management System"
        }

        component backend_container {
            include *
            autolayout lr
            title "Component Diagram: FastAPI Backend"
        }

        styles {
            element "Element" {
                color white
            }
            element "Person" {
                background #116611
                shape person
            }
            element "Software System" {
                background #2D882D
            }
            element "Container" {
                background #55aa55
            }
            element "Component" {
                background #88ee88
                color black
            }
            element "Database" {
                shape cylinder
            }
        }
    }
}
```