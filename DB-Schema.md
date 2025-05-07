🧩 1. Users Table

| Field | Type | Notes |
| --- | --- | --- |
| id | INTEGER (PK) | Primary Key |
| name | TEXT | Full name |
| email | TEXT (UNIQUE) | User email |
| password_hash | TEXT | For non-SSO users |
| sso_provider | TEXT | For SSO login (e.g., Google, Azure) |
| department | TEXT | Optional field |
| is_active | BOOLEAN | For deactivating users |
| created_at | DATETIME |  |

🔐 2. Roles Table

| Field | Type | Notes |
| --- | --- | --- |
| id | INTEGER (PK) |  |
| user_id | INTEGER (FK) | Links to user.id |
| tag | TEXT | What they have access to |
| access | TEXT | What they can do with it |

📦 3. Assets Table

| Field | Type | Notes |
| --- | --- | --- |
| id | INTEGER (PK) |  |
| asset_tag | TEXT (UNIQUE) | Internal identifier |
| name | TEXT | Display name |
| description | TEXT |  |
| status | TEXT | Available, In Use, Maintenance… |
| purchase_date | DATE |  |
| purchase_cost | REAL |  |
| current_value | REAL | For depreciation |
| warranty_expiry | DATE |  |
| location | TEXT | Room, Office, Site, etc. |
| category_id | INTEGER (FK) | Links to categories.id |
| label_id | INTEGER (FK) | Optional for tagging |
| created_at | DATETIME |  |
| kit_id | INTEGER (FK) | Optional for kit |

🗂 4. Asset to Label Table

| Field | Type | Notes |
| --- | --- | --- |
| id | INTEGER (PK) |  |
| asset_id | INTEGER (FK) |  |
| label_id | INTEGER (FK) |  |

🏷 5. Labels Table (for asset tags)

| Field | Type | Notes |
| --- | --- | --- |
| id | INTEGER (PK) |  |
| name | TEXT | e.g., "Remote", "Dev" |

🔗 6. Linked Assets Table

| Field | Type | Notes |
| --- | --- | --- |
| id | INTEGER (PK) |  |
| asset_id | INTEGER (FK) | Main asset |
| linked_id | INTEGER (FK) | Linked asset (e.g., license, device) |
| relationship | TEXT | License, consumable |

👥 7. Asset Assignments Table

| Field | Type | Notes |
| --- | --- | --- |
| id | INTEGER (PK) |  |
| asset_id | INTEGER (FK) |  |
| user_id | INTEGER (FK) |  |
| assigned_by_id | INTEGER (FK) | Manager/admin who assigned |
| assigned_at | DATETIME |  |
| due_date | DATE | For check-in tracking |
| returned_at | DATETIME |  |

📋 8. Requests Table (For asset or check-in requests)

| Field | Type | Notes |
| --- | --- | --- |
| id | INTEGER (PK) |  |
| user_id | INTEGER (FK) | Who made the request |
| asset_id | INTEGER (FK) | Requested asset |
| status | TEXT | Pending, Approved, Rejected |
| type | TEXT | Request or Check-in |
| requested_at | DATETIME |  |
| approved_by | INTEGER (FK) | Manager/admin |

🛒 9. Kits Table (Group of assets)

| Field | Type | Notes |
| --- | --- | --- |
| id | INTEGER (PK) |  |
| name | TEXT | e.g., "Onboarding Kit" |