This was created with the following tool https://editor.swagger.io/

Paste the following back into the tool to see a better visualisation

```yaml
openapi: 3.0.4
info:
  title: Asset Manager
  version: 0.0.1
paths:
  /token/:
    post:
      summary: Login For Access Token
      description: Returns a new JWT for the logged in user
      responses:
        '200':
          description: Success
  /api/users/:
    get:
      summary: Get Users
      description: Gets a list of all the users in the database that the current user is allowed to query
      responses:
        '200':
          description: Success
    post:
      summary: Create User
      description: Creates a new user in the database
      responses:
        '200':
          description: Success
  /api/users/me/:
    get:
      summary: Get Myself
      description: Gets the information about the user who is currently logged in
      responses:
        '200':
          description: Success
  /api/users/{user_id}/:
    parameters: 
      - name: user_id
        in: path
        required: true
        schema: 
          type: integer
          title: User Id
    get:
      summary: Get User
      description: Gets the information about a user based on their ID
      responses:
        '200':
          description: Success
    put:
      summary: Enable User
      description: Enables a user account in the database
      responses:
        '200':
          description: Success
    delete:
      summary: Delete User
      description: Soft deletes a user in the database
      responses:
        '200':
          description: Success
  /api/users/reset-password/:
    put:
      summary: Reset Password Self
      description: Resets a user's password in the database
      responses:
        '200':
          description: Success
  /api/users/{user_id}/reset-password/:
    parameters: 
      - name: user_id
        in: path
        required: true
        schema: 
          type: integer
          title: User Id
    put:
      summary: Reset Password
      description: Resets a user's password in the database
      responses:
        '200':
          description: Success
  /api/roles/:
    get:
      summary: Get All Roles
      description: Gets all the available roles
      responses:
        '200':
          description: Success
  /api/roles/user/{user_id}/:
    parameters: 
      - name: user_id
        in: path
        required: true
        schema: 
          type: integer
          title: User Id
    get:
      summary: Get Roles For User
      description: Gets all the roles for a user based on their ID
      responses:
        '200':
          description: Success
    post:
      summary: Assign Role
      description: Creates a new role for a user
      responses:
        '200':
          description: Success
    delete:
      summary: Delete Role
      description: Removes a role from a user
      responses:
        '200':
          description: Success
  /api/assets/:
    get:
      summary: Get Assets
      description: Gets a list of all the assets in the database that the current user is allowed to query
      responses:
        '200':
          description: Success
    post:
      summary: Create Asset
      description: Create a new asset in the database
      responses:
        '200':
          description: Success
  /api/assets/status/:
    get:
      summary: Get Assets By Status
      description: Gets a list of all the assets in the database by their status
      responses:
        '200':
          description: Success
  /api/assets/{asset_id}/:
    parameters: 
      - name: asset_id
        in: path
        required: true
        schema: 
          type: integer
          title: Asset Id
    get:
      summary: Get Asset
      description: Gets an asset in the database by its ID
      responses:
        '200':
          description: Success
    put:
      summary: Update Asset
      description: Update the information about an asset in the database
      responses:
        '200':
          description: Success
    delete:
      summary: Delete Asset
      description: Soft delete an asset in the database
      responses:
        '200':
          description: Success
  /api/assets/{asset_id}/link/:
    parameters: 
      - name: asset_id
        in: path
        required: true
        schema: 
          type: integer
          title: Asset Id
    post:
      summary: Link Assets
      description: Links one or more assets to an asset in the database
      responses:
        '200':
          description: Success
  /api/assets/{asset_id}/link/{linked_id}/:
    parameters: 
      - name: asset_id
        in: path
        required: true
        schema: 
          type: integer
          title: Asset Id
      - name: linked_id
        in: path
        required: true
        schema: 
          type: integer
          title: Linked Asset Id
    delete:
      summary: Unlink Assets
      description: Deletes a link between assets in the database
      responses:
        '200':
          description: Success
  /api/requests/:
    get:
      summary: Get All Requests To Approve
      description: Get assignments that the current user can approve
      responses:
        '200':
          description: Success
    post:
      summary: Submit Request
      description: Submit a new request
      responses:
        '200':
          description: Success
  /api/requests/approve/:
    post:
      summary: Approve Request
      description: Approve a request for an asset
      responses:
        '200':
          description: Success
  /api/requests/reject/:
    post:
      summary: Reject Request
      description: Reject a request for an asset
      responses:
        '200':
          description: Success
  /api/requests/my/:
    get:
      summary: Get My Requests
      description: Get all my requests that the current user has submitted
      responses:
        '200':
          description: Success
  /api/requests/{request_id}/:
    parameters: 
      - name: request_id
        in: path
        required: true
        schema: 
          type: integer
          title: Request Id
    get:
      summary: Get Request
      description: Get a request by its ID
      responses:
        '200':
          description: Success
  /api/assignments/check-in/:
    post:
      summary: Check In Asset By Asset Id
      description: Check in an item in the database
      responses:
        '200':
          description: Success
  /api/assignments/check-in/{asset_assignment_id}/:
    parameters: 
      - name: asset_assignment_id
        in: path
        required: true
        schema: 
          type: integer
          title: Assignment Id
    post:
      summary: Check In Asset By Assignment Id
      description: Check in an item in the database
      responses:
        '200':
          description: Success
  /api/assignments/check-out/:
    post:
      summary: Check Out Asset
      description: Check out an item in the database
      responses:
        '200':
          description: Success
  /api/assignments/check-out/{request_id}/:
    parameters: 
      - name: request_id
        in: path
        required: true
        schema: 
          type: integer
          title: Request Id
    post:
      summary: Check Out Request
      description: Check out an item in the database
      responses:
        '200':
          description: Success
  /api/assignments/my/:
    get:
      summary: Get My Assignments
      description: Get all assets assigned to the current user
      responses:
        '200':
          description: Success
  /api/assignments/request-return/:
    put:
      summary: Request Assignment Return
      description: Update the return date for an asset
      responses:
        '200':
          description: Success
  /api/assignments/overdue/:
    get:
      summary: Get Overdue
      description: Get all overdue assets for the current user
      responses:
        '200':
          description: Success
  /api/assignments/{assignment_id}/:
    parameters: 
      - name: assignment_id
        in: path
        required: true
        schema: 
          type: integer
          title: Assignment Id
    get:
      summary: Get Assignment By Id
      description: Get all assets assigned to the current user
      responses:
        '200':
          description: Success
  /api/labels/:
    get:
      summary: Get Labels
      description: Gets all the labels in the database
      responses:
        '200':
          description: Success
    post:
      summary: Create Label
      description: Creates a new label
      responses:
        '200':
          description: Success
  /api/labels/assign/user/{user_id}/:
    parameters: 
      - name: user_id
        in: path
        required: true
        schema: 
          type: integer
          title: User Id
    post:
      summary: Assign Label To User
      description: Assigns a label to a user
      responses:
        '200':
          description: Success
    delete:
      summary: Unassign Label From User
      description: Deletes a label from a user
      responses:
        '200':
          description: Success
  /api/labels/assign/asset/{asset_id}/:
    parameters: 
      - name: asset_id
        in: path
        required: true
        schema: 
          type: integer
          title: Asset Id
    post:
      summary: Assign Label To Asset
      description: Assigns a label to an asset
      responses:
        '200':
          description: Success
    delete:
      summary: Unassign Label From Asset
      description: Deletes a label from an asset
      responses:
        '200':
          description: Success
  /api/labels/{label_id}/:
    parameters: 
      - name: label_id
        in: path
        required: true
        schema: 
          type: integer
          title: Label Id
    get:
      summary: Get Label
      description: Get a label
      responses:
        '200':
          description: Success
  /api/maintenance/check-out/:
    post:
      summary: Check Out Asset For Maintenance
      description: Check out an item for maintenance in the database
      responses:
        '200':
          description: Success
  /api/maintenance/check-in/:
    post:
      summary: Check In Asset From Maintenance
      description: Check in an item from maintenance
      responses:
        '200':
          description: Success
  /api/maintenance/due/:
    get:
      summary: Assets Due For Maintenance
      description: Get all assets that are due for maintenance
      responses:
        '200':
          description: Success
```