This MoSCoW prioritization table categorizes the features by priority, ensuring we focus on critical features first.

---

## Must Have

These are the essential features that are required for the minimum viable product (MVP). Without them, the system cannot function properly.

| Title                                | Description                                                              | Role            |
|--------------------------------------|--------------------------------------------------------------------------|-----------------|
| User Account Management              | Allow admins to create, edit, and delete user accounts.                  | Admin           |
| Role & Permission Management         | Implement RBAC to control feature access per role.                       | Admin           |
| Role-Based Access by Department      | Apply access scopes based on departments and roles.                      | Admin           |
| Login with SSO                       | Allow users to log in using Single Sign-On.                              | User            |
| Asset Inventory View                 | Enable managers to view all assets and statuses.                         | Manager         |
| Assigned Asset View                  | Let users see which assets are assigned to them.                         | User            |
| Asset CRUD Audit Logging             | Track all changes (create, update, delete) system-wide.                  | System          |
| Asset Data Validation                | Ensure only valid asset data is saved to the database.                   | System          |
| Assign Assets to Users               | Managers can assign assets to employees.                                 | Manager         |

---

## Should Have

These are important features, but the system can still function without them in the initial release.

| Title                                | Description                                                              | Role            |
|--------------------------------------|--------------------------------------------------------------------------|-----------------|
| Submit Asset Request                 | Users can request assets before pickup.                                  | User            |
| Request Approval Flow                | Managers can approve and issue assets after request.                     | Manager         |
| Notification for Maintenance Due     | Notify manager when an asset needs maintenance.                          | System          |
| Email Reminders for Returns          | Notify users to return checked-out items.                                | User            |
| Stock Level Alerts                   | Alert manager when stock drops below threshold.                          | Manager         |
| Overdue Checkout/Maintenance Alerts  | Notify manager of extended usage or repair delays.                       | Manager         |
| Schedule Asset Maintenance           | Allow managers to schedule and track maintenance.                        | Manager         |
| Maintenance Report View              | Let managers view maintenance history per asset.                         | Manager         |
| Scan Assets On-Site                  | Scan QR codes to view asset info on mobile.                              | Manager/User    |
| Generate QR Codes for Assets         | Automatically generate QR codes for labelling.                           | Manager         |
| Asset History & Checkout Logs        | Show access, changes, and checkout history.                              | Compliance Officer |
| Export Audit Logs                    | Download change logs for compliance.                                     | Compliance Officer |

---

## Could Have

These features are nice-to-haves and can be added in later stages for improving system efficiency or user experience.

| Title                                | Description                                                              | Role            |
|--------------------------------------|--------------------------------------------------------------------------|-----------------|
| Asset Labelling                      | Allow labels/tags for easier asset searching.                            | Manager         |
| Link Related Assets                  | Link hardware with related software/licenses.                            | Manager/User    |
| Bulk Import/Export via CSV           | Import/export asset data for setup or migration.                         | Manager         |
| Group Assets into Kits               | Allow managers to group and assign kits of assets.                       | Manager         |
| REST API Access                      | Provide developer access to key system data via API.                     | Developer       |
| Manual & Scheduled Check-In Requests | Allow managers to request check-in for high-value items.                 | Manager         |

---

## Won't Have

These features are not part of the initial scope and will be deferred to a later phase or excluded from this release.

| Title                                | Description                                                              | Role            |
|--------------------------------------|--------------------------------------------------------------------------|-----------------|
| Forecast Asset Replacement Costs     | Show replacement planning and asset lifespan estimates.                  | Finance Manager |
| Mobile App Support                   | Provide native mobile app support for asset management.                  | User            |
| Multi-Language Support               | Support for multiple languages in the UI.                                | User            |
| Advanced Reporting & Analytics       | Advanced reporting tools for asset lifecycle analysis and forecasting.   | Manager/Finance |
| Integration with Third-Party Tools   | Integrate with external software tools (e.g., accounting or ERP systems).| Admin/Manager   |
| Customizable Dashboards              | Allow managers to customize their dashboard with widgets and data points.| Manager         |
| Predictive Maintenance Analytics     | Use ML or predictive analytics to forecast maintenance needs             | Manager/Technician |
| Integration with IoT Devices         | Integrate with IoT-enabled assets to track assets in real-time.          | System          |
| Asset Depreciation Management        | Automatically calculate and track asset depreciation over time.          | Finance Manager |
