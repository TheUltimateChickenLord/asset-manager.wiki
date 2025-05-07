# Users Table
| Field         | Type          | Notes                  |
| ------------- | ------------- | ---------------------- |
| id            | INTEGER (PK)  | Primary Key            |
| name          | TEXT          | Full name              |
| email         | TEXT (UNIQUE) | User email             |
| password_hash | TEXT          |                        |
| password_salt | TEXT          |                        |
| is_active     | BOOLEAN       | For deactivating users |
| created_at    | DATETIME      |                        |

# Roles Table
| Field   | Type         | Notes                    |
| ------- | ------------ | ------------------------ |
| id      | INTEGER (PK) |                          |
| user_id | INTEGER (FK) | Links to user.id         |
| scope   | TEXT         | What they have access to |
| role    | TEXT         | What they can do with it |

# Assets Table
| Field            | Type          | Notes                                         |
| ---------------- | ------------- | --------------------------------------------- |
| id               | INTEGER (PK)  |                                               |
| asset_tag        | TEXT (UNIQUE) | Internal identifier                           |
| name             | TEXT          | Display name                                  |
| description      | TEXT          |                                               |
| status           | TEXT          | Available, In Use, Maintenance…               |
| purchase_date    | DATE          |                                               |
| purchase_cost    | REAL          |                                               |
| created_at       | DATETIME      |                                               |
| kit_id           | INTEGER (FK)  | Optional for kit                              |
| last_maintenance | DATETIME      |                                               |
| maintenance_rate | INTEGER       | Time in days until next required maintenance  |

# Label Mapping Table
| Field     | Type         | Notes               |
| --------- | ------------ | ------------------- |
| id        | INTEGER (PK) |                     |
| item_id   | INTEGER (FK) | id of user or asset |
| label_id  | INTEGER (FK) |                     |
| item_type | TEXT         | User or Asset       |

# Labels Table (for asset tags)
| Field | Type         | Notes                 |
| ----- | ------------ | --------------------- |
| id    | INTEGER (PK) |                       |
| name  | TEXT         | e.g., "Remote", "Dev" |

# Linked Assets Table
| Field        | Type         | Notes                                |
| ------------ | ------------ | ------------------------------------ |
| id           | INTEGER (PK) |                                      |
| asset_id     | INTEGER (FK) | Main asset                           |
| linked_id    | INTEGER (FK) | Linked asset (e.g., license, device) |
| relationship | TEXT         | License, consumable                  |

# Asset Assignments Table
| Field          | Type         | Notes                      |
| -------------- | ------------ | -------------------------- |
| id             | INTEGER (PK) |                            |
| asset_id       | INTEGER (FK) |                            |
| user_id        | INTEGER (FK) |                            |
| assigned_by_id | INTEGER (FK) | Manager/admin who assigned |
| assigned_at    | DATETIME     |                            |
| due_date       | DATE         | For check-in tracking      |
| returned_at    | DATETIME     |                            |

# Requests Table
| Field         | Type         | Notes                        |
| ------------- | ------------ | ---------------------------- |
| id            | INTEGER (PK) |                              |
| user_id       | INTEGER (FK) | Who made the request         |
| asset_id      | INTEGER (FK) | Requested asset              |
| status        | TEXT         | Pending, Approved, Rejected  |
| justification | TEXT         | Why the user needs the asset |
| requested_at  | DATETIME     |                              |
| approved_by   | INTEGER (FK) | Manager/admin                |

# Kits Table (Group of assets)
| Field | Type         | Notes                  |
| ----- | ------------ | ---------------------- |
| id    | INTEGER (PK) |                        |
| name  | TEXT         | e.g., "Onboarding Kit" |

![erd](https://github.com/user-attachments/assets/8ede7be4-5664-4bd4-9df2-ebfbd36a7562)
