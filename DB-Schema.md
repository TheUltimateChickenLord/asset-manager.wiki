# Users Table
| Field          | Type          | Notes                        |
| -------------- | ------------- | ---------------------------- |
| id             | INTEGER (PK)  | Primary Key                  |
| name           | TEXT (UNIQUE) | Full name                    |
| email          | TEXT (UNIQUE) | User email                   |
| password_hash  | TEXT          |                              |
| password_salt  | TEXT          |                              |
| is_disabled    | BOOLEAN       | For deactivating users       |
| is_deleted     | BOOLEAN       | For soft deleting users      |
| created_at     | DATETIME      |                              |
| reset_password | BOOLEAN       | Reset required on next login |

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
| last_maintenance | DATETIME      |                                               |
| maintenance_rate | INTEGER       | Time in days until next required maintenance  |
| is_deleted       | BOOLEAN       | For soft deleting assets                      |

# Label Mapping User Table
| Field     | Type         | Notes      |
| --------- | ------------ | ---------- |
| id        | INTEGER (PK) |            |
| item_id   | INTEGER (FK) | id of user |
| label_id  | INTEGER (FK) |            |

# Label Mapping Asset Table
| Field     | Type         | Notes       |
| --------- | ------------ | ----------- |
| id        | INTEGER (PK) |             |
| item_id   | INTEGER (FK) | id of asset |
| label_id  | INTEGER (FK) |             |

# Labels Table (for asset tags)
| Field | Type         | Notes                 |
| ----- | ------------ | --------------------- |
| id    | INTEGER (PK) |                       |
| name  | TEXT         | e.g., "Remote", "Dev" |

# Linked Assets Table
| Field        | Type         | Notes                                   |
| ------------ | ------------ | --------------------------------------- |
| id           | INTEGER (PK) |                                         |
| asset_id     | INTEGER (FK) | Main asset                              |
| linked_id    | INTEGER (FK) | Linked asset (e.g., license, device)    |
| relationship | TEXT         | 'License', 'Consumable' or 'Peripheral' |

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

![ERD drawio](https://github.com/user-attachments/assets/d47135ea-a9aa-40e8-9d13-61aedeb5b52a)
