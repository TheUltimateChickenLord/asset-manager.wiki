This page outlines the **functional** and **non-functional** requirements for the Asset Manager.

---

# Functional Requirements

Functional requirements define the behaviours and features of the system.

## 1. User Authentication and Authorization
- **FR1.1**: The system shall allow users to log in using Single Sign-On (SSO) or traditional username/password authentication.
- **FR1.2**: The system shall implement Role-Based Access Control (RBAC) to manage user permissions based on roles
- **FR1.3**: The system shall allow admins to create and update user accounts.
- **FR1.4**: The system shall allow admins to assign roles to users, controlling access to specific features.
- **FR1.5**: The system shall allow admins to deactivate or delete users, revoking their access.

## 2. Asset Management
- **FR2.1**: The system shall allow managers to add new assets, including details such as asset type, serial number, purchase date, and status.
- **FR2.2**: The system shall allow assets to be assigned to users.
- **FR2.3**: The system shall allow managers to schedule and track asset maintenance.
- **FR2.4**: The system shall allow managers to link related assets (e.g., devices to software licenses).
- **FR2.5**: The system shall allow users to view all assets assigned to them.
- **FR2.6**: The system shall allow users to scan QR codes to retrieve asset details.
- **FR2.7**: The system shall generate QR codes for each asset for physical labelling.

## 3. Asset Checkout and Return
- **FR3.1**: The system shall allow users to request asset check-out before physically picking up the asset.
- **FR3.2**: The system shall allow managers to approve or reject asset check-out requests.
- **FR3.3**: The system shall track the checkout period and notify managers when assets are overdue for return.
- **FR3.4**: The system shall allow assets to be checked back in and update their status as available.

## 4. Notifications and Alerts
- **FR4.1**: The system shall notify managers when asset stock is low.
- **FR4.2**: The system shall send email reminders to users for asset return deadlines.
- **FR4.3**: The system shall notify managers of scheduled or overdue asset maintenance.
- **FR4.4**: The system shall notify users of approved asset requests.

## 5. Reports and Audit Logs
- **FR5.1**: The system shall generate reports detailing asset status, maintenance history, and inventory levels.
- **FR5.2**: The system shall keep an audit log of all asset-related actions (CRUD operations).
- **FR5.3**: The system shall provide export options for audit logs and reports in formats such as CSV.

## 6. Asset Data Management
- **FR6.1**: The system shall allow bulk import and export of asset data via CSV.
- **FR6.2**: The system shall allow assets to be grouped together into kits for bulk checkout.

---

# Non-Functional Requirements

Non-functional requirements describe the system's performance, security, reliability, and other quality attributes.

## 1. Performance
- **NFR1.1**: The system shall respond to user actions (e.g., logins, asset searches) within 2 seconds under normal operating conditions.
- **NFR1.2**: The system shall support concurrent access by at least 10 users without significant performance degradation.

## 2. Security
- **NFR2.1**: The system shall use HTTPS for secure communication between the client and the server.
- **NFR2.2**: Passwords shall be stored securely using hashing and salting algorithms.
- **NFR2.3**: The system shall support Single Sign-On (SSO) using OAuth2 or SAML for secure authentication.
- **NFR2.4**: The system shall prevent unauthorized access using Role-Based Access Control (RBAC).

## 3. Reliability
- **NFR3.1**: The system shall have an uptime of 99.9% or better.
- **NFR3.2**: The system shall handle failures gracefully, providing meaningful error messages to users and system administrators.

## 5. Maintainability
- **NFR5.1**: The system shall be designed to allow for easy updates.
- **NFR5.2**: The system shall have comprehensive documentation, including code comments.
- **NFR5.3**: The system shall support automated testing for core functionality.

## 6. Usability
- **NFR6.1**: The system shall have an intuitive user interface (UI) that is easy to navigate for users of all technical skill levels.

## 7. Compliance
- **NFR7.1**: The system shall comply with applicable data protection regulations (e.g., UK-GDPR, DPA) to protect user privacy.
- **NFR7.2**: The system shall allow administrators to export audit logs to meet regulatory requirements.

---

# Version History

| Version | Date       | Description                | Author         |
|---------|------------|----------------------------|----------------|
| 1.0     | 2025-05-06 | Initial document creation  | Project Team   |
