**[查看中文版](admin-api_cn.md)**

# Admin API Documentation

## Overview

StoreFS provides a RESTful Admin API for managing the system's users, policies, buckets, and nodes. These APIs are primarily used for web management consoles and automated operations.

## Basic Information

### Protocol and Port

- **Protocol**: HTTP (HTTPS is recommended for production environments)
- **Default Port**: Same as node port (7946)
- **API Prefix**: `/api`

### Authentication Method

Admin API authenticates requests with a Bearer token (JWT session token or Personal Access Token) obtained through the login endpoint.

## Implemented API Interfaces

### 1. Authentication

#### 1.1 Login

**URL**: `POST /api/auth/login`

**Request**:
```json
{
  "username": "admin",
  "password": "admin123"
}
```

**Response**:
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "1",
    "name": "admin",
    "role": "admin"
  }
}
```

**Error Response**:
- 401 Unauthorized: Incorrect username or password

#### 1.2 Get Current User Info

**URL**: `GET /api/auth/user`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "id": "1",
  "name": "admin",
  "role": "admin",
  "accessKey": "AKIA1234567890",
  "secretKey": "abcdef1234567890"
}
```

#### 1.3 Change Password

**URL**: `PUT /api/auth/change-password`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Request**:
```json
{
  "oldPassword": "admin123",
  "newPassword": "newpassword"
}
```

**Response**:
```json
{
  "message": "password changed successfully"
}
```

#### 1.4 Logout

Logs out and revokes the current JWT token. After revocation, the token can no longer be used for subsequent requests.

**URL**: `POST /api/auth/logout`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response (200)**:
```json
{
  "message": "logged out"
}
```

**Response (401)** — Authentication required or token already expired/revoked.

> Note: The `X-New-Access-Token` sliding renewal header is not issued on logout; the revoked token becomes invalid immediately on all cluster nodes.

#### 1.5 MFA (Multi-Factor Authentication)

MFA adds an extra layer of security using TOTP (Time-based One-Time Password). When enabled, users must provide a verification code from an authenticator app (e.g., Google Authenticator, Microsoft Authenticator) after password login.

##### 1.5.1 Enable MFA Setup

Generates a TOTP secret and returns a QR code URI along with backup codes. MFA is not yet active at this stage — call the verify endpoint to complete activation.

**URL**: `POST /api/auth/mfa/enable`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "success": true,
  "secret": "JBSWY3DPEHPK3PXP",
  "uri": "otpauth://totp/StoreFS:mycluster:admin?secret=JBSWY3DPEHPK3PXP&issuer=StoreFS&algorithm=SHA1&digits=6&period=30",
  "qr": "data:image/png;base64,iVBORw0KGgo...",
  "backupCodes": ["ABCD-EFGH", "IJKL-MNOP", "QRST-UVWX", "YZ12-3456", "7890-ABCD", "EFGH-IJKL", "MNOP-QRST", "UVWX-YZ12"]
}
```

> **Note**: The authenticator app groups the account under `StoreFS` and displays the label as `<clustername>:<username>` (e.g., `mycluster:admin`). This distinguishes accounts across different clusters.

##### 1.5.2 Verify MFA Setup

Verifies a TOTP code and activates MFA for the user.

**URL**: `POST /api/auth/mfa/verify`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Request**:
```json
{
  "code": "123456"
}
```

**Response**:
```json
{
  "success": true,
  "message": "MFA enabled successfully",
  "pat": "stfs_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

> **Note**: A Personal Access Token (PAT) is auto-generated for programmatic access. Use the PAT instead of password for API calls that require authentication.

##### 1.5.3 Get MFA Status

**URL**: `GET /api/auth/mfa/status`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "mfaEnabled": true,
  "backupCodeCount": 8
}
```

##### 1.5.4 Verify Login with MFA

After password login, if MFA is enabled, the login response returns `mfaRequired: true`. Use this endpoint to complete authentication with a TOTP code or backup code.

**URL**: `POST /api/auth/mfa/verify-login`

**Request**:
```json
{
  "token": "temp_jwt_token_from_login",
  "code": "123456"
}
```

**Response**:
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "1",
    "name": "admin",
    "role": "admin"
  }
}
```

##### 1.5.5 Disable MFA

**URL**: `POST /api/auth/mfa/disable`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Request**:
```json
{
  "password": "current_password"
}
```

**Response**:
```json
{
  "success": true,
  "message": "MFA disabled successfully"
}
```

##### 1.5.6 Recreate Backup Codes

**URL**: `POST /api/auth/mfa/backup-codes`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Request**:
```json
{
  "password": "current_password"
}
```

**Response**:
```json
{
  "success": true,
  "backupCodes": ["ABCD-EFGH", "IJKL-MNOP", "..."]
}
```

### 2. User Management

#### 2.1 List Users

**URL**: `GET /api/users`

**Request Parameters**:
- `page` (optional): Page number, default 1
- `pageSize` (optional): Number per page, default 20, max 100
- `sortBy` (optional): Sort field, default `created_at`
- `sortOrder` (optional): Sort order, `asc` or `desc`, default `desc`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "users": [
    {
      "id": "1",
      "name": "admin",
      "email": "admin@example.com",
      "role": "admin",
      "created_at": "2023-01-01 12:00:00"
    }
  ],
  "total": 1,
  "page": 1,
  "pageSize": 20
}
```

#### 2.2 Get User

**URL**: `GET /api/users/:id`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "id": "1",
  "name": "admin",
  "email": "admin@example.com",
  "role": "admin",
  "accessKey": "AKIA1234567890",
  "secretKey": "abcdef1234567890",
  "created_at": "2023-01-01 12:00:00"
}
```

#### 2.3 Create User

**URL**: `POST /api/users`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Request**:
```json
{
  "username": "testuser",
  "password": "password123",
  "email": "testuser@example.com",
  "role": "user"
}
```

**Response**:
```json
{
  "id": "2",
  "name": "testuser",
  "email": "testuser@example.com",
  "role": "user",
  "accessKey": "",
  "secretKey": "",
  "created_at": "2023-01-02 10:00:00"
}
```

**Request Fields**:
| Field | Type | Description |
|-------|------|-------------|
| `username` | string | Required. Username (3-63 chars, lowercase letters, digits, `_`, `-`, `.`) |
| `password` | string | Required. Initial password |
| `email` | string | Required. Unique, case-insensitive (enforced by the unique index `index_users_email`) |
| `role` | string | Required. `super_admin`, `group_admin`, or `user` |
| `groupId` | integer | Required for non-super-admin users. Group to place the user in |
| `mustChangePassword` | boolean | Optional. Force password change on next login |
| `bypass` | boolean | Optional. Bypass permission checks |

#### 2.4 Update User

**URL**: `PUT /api/users/:id`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Request**:
```json
{
  "username": "updateduser",
  "email": "updateduser@example.com",
  "role": "admin"
}
```

**Response**:
```json
{
  "id": "2",
  "name": "updateduser",
  "email": "updateduser@example.com",
  "role": "admin",
  "accessKey": "",
  "secretKey": "",
  "created_at": "2023-01-02 10:00:00"
}
```

**Request Fields**:
| Field | Type | Description |
|-------|------|-------------|
| `username` | string | Optional. New username |
| `email` | string | Optional when updating. New email (trimmed). When non-empty it must be unique among other users (unique index `index_users_email`); empty leaves it unchanged |
| `role` | string | Optional. New role |
| `groupId` | integer | Optional. New group ID |
| `mustChangePassword` | boolean | Optional. Force password change on next login |

#### 2.5 Delete User

**URL**: `DELETE /api/users/:id`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "message": "user deleted successfully"
}
```

#### 2.6 Reset Password

**URL**: `PUT /api/users/:id/reset-password`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Request**:
```json
{
  "password": "newpassword"
}
```

**Response**:
```json
{
  "message": "password reset successfully"
}
```

#### 2.7 Disable MFA

**Required Role**: `super_admin` (any user), `group_admin` (own group users only)

**URL**: `PUT /api/users/:id/disable-mfa`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "message": "MFA disabled successfully"
}
```

This endpoint disables MFA for the target user, clears the TOTP secret, and deletes all backup codes. The user will need to re-enable MFA and scan a new QR code on their next login.

#### 2.8 Access Key Management

##### 2.7.1 Get User Access Keys

**URL**: `GET /api/users/:id/access-keys`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
[
  {
    "id": "1",
    "accessKey": "AKIA1234567890",
    "secretKey": "abcdef1234567890",
    "createdAt": "2023-01-01 12:00:00"
  }
]
```

##### 2.7.2 Create Access Key

**URL**: `POST /api/users/:id/access-keys`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "id": "1",
  "accessKey": "AKIA9876543210",
  "secretKey": "0987654321fedcba",
  "createdAt": "2023-01-01 12:00:00"
}
```

##### 2.7.3 Update Access Key

**URL**: `PUT /api/users/:id/access-keys`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Request**:
```json
{
  "accessKey": "AKIA9876543210",
  "secretKey": "0987654321fedcba"
}
```

**Response**:
```json
{
  "id": "1",
  "accessKey": "AKIA9876543210",
  "secretKey": "0987654321fedcba",
  "createdAt": "2023-01-01 12:00:00"
}
```

##### 2.7.4 Delete Access Key

**URL**: `DELETE /api/users/:id/access-keys`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "message": "access keys deleted successfully"
}
```

### 3. Policy Management

#### 3.1 List Policies

**URL**: `GET /api/policies`

**Request Parameters**:
- `page` (optional): Page number, default 1
- `pageSize` (optional): Number per page, default 20, max 100
- `sortBy` (optional): Sort field, default `created_at` (also supports `group_id`)
- `sortOrder` (optional): Sort order, `asc` or `desc`, default `desc`
- `search` (optional): Name substring filter
- `groupId` (optional, super_admin only): Filter to a single group (`0` = global only)

**Visibility**: super_admin sees all policies; group_admin and regular users
only see global policies (`groupId: "0"`) plus their own group's policies.

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "policies": [
    {
      "id": "1",
      "name": "default",
      "type": "replicas",
      "replicas": 2,
      "dataShards": 0,
      "parityShards": 0,
      "dc": [],
      "groupId": "0",
      "createdAt": "2023-01-01 12:00:00"
    }
  ],
  "total": 1,
  "page": 1,
  "pageSize": 20
}
```

**DC Field Description**:
- `dc` is a JSON array of allowed data center names. An empty array `[]` means no DC restriction (legacy mode). Examples: `["dc1"]` for single-DC, `["dc1","dc2"]` for multi-DC. See [DC Awareness Documentation](../dc.md) for details.

**Group Field Description**:
- `groupId` is a string (JS-safe int64). `"0"` = global policy; `groupName` is present when `groupId != "0"`. Policy names are unique per group.

#### 3.2 Get Policy

**URL**: `GET /api/policies/:id`

Visibility rules apply: a policy outside the caller's visible groups returns `404`.

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "id": "1",
  "name": "default",
  "type": "replicas",
  "replicas": 2,
  "dataShards": 0,
  "parityShards": 0,
  "groupId": "0",
  "createdAt": "2023-01-01 12:00:00"
}
```

#### 3.3 Create Policy

**URL**: `POST /api/policies`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Request**:
```json
{
  "name": "my-policy",
  "type": "ec",
  "replicas": 0,
  "dataShards": 4,
  "parityShards": 2,
  "groupId": "0"
}
```

**Response**:
```json
{
  "id": "2",
  "name": "my-policy",
  "type": "ec",
  "replicas": 0,
  "dataShards": 4,
  "parityShards": 2,
  "dc": [],
  "groupId": "0",
  "createdAt": "2023-01-02 10:00:00"
}
```

**Policy Type Description**:
- `replicas`: Replica policy, requires setting the `replicas` parameter. At write time, at least `N` online writable eligible nodes are required and **all `N` replica writes must succeed**.
- `ec`: Erasure coding policy, requires setting `dataShards` (`k`) and `parityShards` (`m`). At write time, at least `k + m` online writable eligible nodes are required and **all `k + m` shard writes must succeed**; read-time tolerance for up to `m` missing/corrupt shards does not allow partial write success.
- **Write-time eligibility**: offline, `taint`, `removed`, `forgotten`, and `decommission` nodes are excluded; for policies with a non-empty `dc` constraint, only nodes in the allowed DCs are counted.

**Group Ownership**:
- `groupId` (optional): Owning group. Omitted/empty means the caller's default scope — group_admin → own group, super_admin → global (`"0"`).
- group_admin may only create policies in its own group; super_admin may target global (`"0"`) or any group.
- Policy names are unique per group; different groups may reuse a name.
- Regular users cannot create policies (`403`).

#### 3.4 Update Policy

**URL**: `PUT /api/policies/:id`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Request**:
```json
{
  "name": "updated-policy"
}
```

**Response**:
```json
{
  "id": "2",
  "name": "updated-policy",
  "type": "replicas",
  "replicas": 2,
  "dataShards": 0,
  "parityShards": 0,
  "dc": [],
  "groupId": "0",
  "createdAt": "2023-01-02 10:00:00"
}
```

**Mutation rules**:
- **After a policy is created, only `name` and the owning `groupId` may change.**
  `type`, `dc`, `replicas`, `dataShards`, and `parityShards` are frozen. Any
  request that supplies one of these with a value different from the stored one
  is rejected with `409` and an error such as `cannot modify policy type after
  creation`.
- **`groupId` (group reassignment) is super_admin only.** group_admin can never
  change a policy's group (this also prevents it from claiming a global policy
  into its own group → `403`).
- A policy that is used as some group's default policy cannot be moved to
  another group (`409`) — that group's members would otherwise lose visibility
  of their own default. Existing buckets that reference the policy are **not**
  affected: they are bound by `policyId` and the data path never consults the
  policy's group.
- Omitting a field, or sending the existing value back, is a no-op and allowed
  (partial-update semantics: `replicas`/`dataShards`/`parityShards` use `0` =
  not provided; `type` uses `""`; `dc` uses absent; `groupId` uses absent/empty).
  `ec` and `erasure` are treated as the same type.

**Permissions**:
- group_admin may only update its own group's policies (global policies are read-only → `403`); super_admin may update any policy.
- Only super_admin may reassign a policy to a different group.

#### 3.5 Delete Policy

**URL**: `DELETE /api/policies/:id`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "message": "policy deleted successfully"
}
```

### 4. Bucket Management

#### 4.1 List Buckets

**URL**: `GET /api/buckets`

**Request Parameters**:
- `page` (optional): Page number, default 1
- `pageSize` (optional): Number per page, default 20, max 100
- `sortBy` (optional): Sort field, default `created_at`
- `sortOrder` (optional): Sort order, `asc` or `desc`, default `desc`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "buckets": [
    {
      "id": "1",
      "name": "mybucket",
      "policyId": "1",
      "policyName": "default",
      "policyType": "replicas",
      "ownerId": "1",
      "ownerName": "admin",
      "userPermission": "FULL_CONTROL",
      "canReadAcl": true,
      "canWrite": true,
      "versioning": "Unversioned",
      "isLocked": false,
      "lockMode": "COMPLIANCE",
      "retention": "30",
      "isPublic": false,
      "isEncrypted": true,
      "createdAt": "2023-01-01 12:00:00"
    }
  ],
  "total": 1,
  "page": 1,
  "pageSize": 20
}
```

**New Fields** (since v0.4.0):

| Field | Type | Description |
|-------|------|-------------|
| `userPermission` | string | Current user's effective S3 permission on the bucket (`FULL_CONTROL`, `READ, WRITE`, `READ`, or empty) |
| `canReadAcl` | bool | Whether the current user can read the bucket ACL |
| `canWrite` | bool | Whether the current user can write/delete objects in the bucket |
| `versioning` | string | Versioning status: `Unversioned`, `Enabled`, or `Suspended` |
| `isLocked` | bool | Whether object lock is enabled |
| `lockMode` | string | Object lock mode: `COMPLIANCE` or `GOVERNANCE` |
| `retention` | string | Default retention period in days |
| `isPublic` | bool | Whether public read access is enabled |
| `isEncrypted` | bool | Whether server-side encryption is enabled |

#### 4.2 Get Bucket

**URL**: `GET /api/buckets/:id-or-name`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "id": "1",
  "name": "mybucket",
  "policyId": "1",
  "policyName": "default",
  "policyType": "replicas",
  "ownerId": "1",
  "ownerName": "admin",
  "userPermission": "FULL_CONTROL",
  "canReadAcl": true,
  "canWrite": true,
  "versioning": "Unversioned",
  "isLocked": false,
  "lockMode": "COMPLIANCE",
  "retention": "30",
  "isPublic": false,
  "isEncrypted": true,
  "lastUpdatedAt": "2023-01-01 12:00:00",
  "createdAt": "2023-01-01 12:00:00",
  "tags": []
}
```

#### 4.3 Create Bucket

**URL**: `POST /api/buckets`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Request**:
```json
{
  "name": "newbucket",
  "policyId": "1",
  "ownerId": "1"
}
```

**Response**:
```json
{
  "id": "2",
  "name": "newbucket",
  "policyId": "1",
  "ownerId": "1",
  "createdAt": "2023-01-02 10:00:00"
}
```

**Policy visibility**: `policyId` (and any policy resolved from the owner
group's default when omitted) must be visible to the caller — global policies
or the caller's own group's policies. Others return `403`.

#### 4.4 Update Bucket

**URL**: `PUT /api/buckets/:id-or-name`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Request**:
```json
{
  "name": "updatedbucket",
  "policyId": "2",
  "ownerId": "1"
}
```

**Response**:
```json
{
  "id": "2",
  "name": "updatedbucket",
  "policyId": "2",
  "ownerId": "1",
  "createdAt": "2023-01-02 10:00:00"
}
```

#### 4.5 Delete Bucket

**URL**: `DELETE /api/buckets/:id-or-name`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "message": "bucket deleted successfully"
}
```

**Note**: Only empty buckets can be deleted.

#### 4.6 Get Bucket ACL

**URL**: `GET /api/buckets/:id-or-name/acl`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "bucketId": "2081560956567031808",
  "ownerId": "1",
  "ownerName": "admin",
  "grants": [
    {
      "id": "1",
      "granteeId": "1",
      "granteeName": "admin",
      "granteeType": "canonical_user",
      "permission": "FULL_CONTROL"
    },
    {
      "granteeType": "all_users",
      "granteeUri": "http://acs.amazonaws.com/groups/global/AllUsers",
      "permission": "READ"
    }
  ]
}
```

**Grantee Types**:
| granteeType | Description |
|-------------|-------------|
| `canonical_user` | Specific user identified by `granteeId` |
| `all_users` | All users (including anonymous), URI: `http://acs.amazonaws.com/groups/global/AllUsers` |
| `authenticated_users` | Any authenticated user, URI: `http://acs.amazonaws.com/groups/global/AuthenticatedUsers` |

**Permissions**: `FULL_CONTROL`, `WRITE`, `READ`, `READ_ACP`, `WRITE_ACP`

#### 4.7 Set Bucket ACL

**URL**: `PUT /api/buckets/:id-or-name/acl`

**Request Header**:
```http
Authorization: Bearer <token>
Content-Type: application/json
```

**Request**:
```json
{
  "grants": [
    {
      "granteeId": "1",
      "granteeType": "canonical_user",
      "permission": "FULL_CONTROL"
    },
    {
      "granteeType": "all_users",
      "permission": "READ"
    }
  ]
}
```

**Response**:
```json
{
  "status": "ok"
}
```

**Notes**:
- Owner always retains `FULL_CONTROL` automatically (added if missing)
- Duplicate grants (same grantee + permission) are deduplicated
- Replaces all existing ACL entries atomically

**Error Responses**:
- 400 Bad Request: Invalid bucket ID or request body
- 403 Forbidden: No permission
- 404 Not Found: Bucket does not exist

#### 4.8 Bucket Notification Management

##### 4.8.1 List Bucket Notifications

**URL**: `GET /api/buckets/:id-or-name/notifications`

**Required Permission**: `READ` or `FULL_CONTROL` on the bucket

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "notifications": [
    {
      "id": "1",
      "bucketId": "1",
      "url": "https://hooks.example.com/webhook",
      "events": "s3:ObjectCreated:*",
      "filterPrefix": "images/",
      "filterSuffix": "",
      "format": "native",
      "enabled": true,
      "retryCount": 10,
      "retryInterval": 1,
      "createdAt": "2025-01-01 12:00:00",
      "lastUpdateAt": "2025-01-01 12:00:00"
    }
  ],
  "total": 1
}
```

##### 4.8.2 Create Bucket Notification

**URL**: `POST /api/buckets/:id-or-name/notifications`

**Required Permission**: `WRITE` or `FULL_CONTROL` on the bucket

**Request**:
```json
{
  "url": "https://hooks.example.com/webhook",
  "secret": "your-hmac-secret",
  "events": "s3:ObjectCreated:Put,s3:ObjectRemoved:Delete",
  "filterPrefix": "images/",
  "filterSuffix": ".jpg",
  "format": "native",
  "enabled": true,
  "retryCount": 10,
  "retryInterval": 1
}
```

**Response** (201 Created): Returns the created notification object.

##### 4.8.3 Get Notification

**URL**: `GET /api/notifications/:id`

**Required Permission**: `READ` or `FULL_CONTROL` on the associated bucket

##### 4.8.4 Update Notification

**URL**: `PUT /api/notifications/:id`

**Required Permission**: `WRITE` or `FULL_CONTROL` on the associated bucket

**Request**: All fields optional — only provided fields are updated.

##### 4.8.5 Delete Notification

**URL**: `DELETE /api/notifications/:id` or `DELETE /api/buckets/:bucketId/notifications/:notificationId`

##### 4.8.6 Test Webhook

**URL**: `POST /api/notifications/test`

**Request**:
```json
{
  "url": "https://hooks.example.com/webhook",
  "secret": "your-hmac-secret",
  "format": "native"
}
```

**Response**:
```json
{
  "success": true,
  "statusCode": 200,
  "body": "OK"
}
```

For detailed documentation, refer to: [Notification Documentation](notification.md)

#### 4.9 Bucket Lifecycle Management

##### 4.9.1 Get Bucket Lifecycle Rules

**URL**: `GET /api/buckets/:id-or-name/lifecycle`

**Required Permission**: `READ` or `FULL_CONTROL` on the bucket

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "rules": [
    {
      "id": "2087104432666841088",
      "bucket_id": "2087104436177473536",
      "rule_id": "ExpireLogs",
      "status": "Enabled",
      "filter_prefix": "logs/",
      "expiration_days": 30
    }
  ]
}
```

##### 4.9.2 Set Bucket Lifecycle Rules

**URL**: `PUT /api/buckets/:id-or-name/lifecycle`

**Required Permission**: `WRITE` or `FULL_CONTROL` on the bucket

**Request Header**:
```http
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body**:
```json
{
  "rules": [
    {
      "rule_id": "ExpireLogs",
      "status": "Enabled",
      "filter_prefix": "logs/",
      "expiration_days": 30
    }
  ]
}
```

**Response**: `{"status": "ok"}`

##### 4.9.3 Delete Bucket Lifecycle Rules

**URL**: `DELETE /api/buckets/:id-or-name/lifecycle`

**Required Permission**: `WRITE` or `FULL_CONTROL` on the bucket

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**: `{"status": "ok"}`

#### 4.10 Lifecycle Scanner Configuration

Global lifecycle scanner settings. **Super admin only**.

##### 4.10.1 Get Scanner Config

**URL**: `GET /api/lifecycle/config`

**Required Permission**: `super_admin`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "enabled": true,
  "scan_interval": "1h0m0s"
}
```

##### 4.10.2 Update Scanner Config

**URL**: `PUT /api/lifecycle/config`

**Required Permission**: `super_admin`

**Request Header**:
```http
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body**:
```json
{
  "enabled": true,
  "scan_interval": "1h"
}
```

**Response**: `{"status": "ok"}`

#### 4.11 Bucket Policy Management

Manage the S3 bucket policy of any bucket through the Admin API. The policy is stored and returned as a **raw JSON string** (byte-for-byte; formatting and key order are preserved). This shares the same underlying policy store as the S3 `?policy` sub-resource.

##### 4.11.1 Get Bucket Policy

**URL**: `GET /api/buckets/{id}/policy`

**Required Permission**: bucket owner / admin with bucket access

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response** (200 OK): a policy that does not exist returns an empty string:
```json
{
  "policy": "{\"Version\":\"2012-10-17\",\"Statement\":[...]}"
}
```

##### 4.11.2 Put Bucket Policy

**URL**: `PUT /api/buckets/{id}/policy`

**Required Permission**: bucket owner / admin with bucket access

**Request Header**:
```http
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body**:
```json
{
  "policy": "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Effect\":\"Allow\",\"Principal\":\"*\",\"Action\":\"s3:GetObject\",\"Resource\":\"arn:aws:s3:::mybucket/*\"}]}"
}
```

**Description**:
- The policy is validated as a well-formed policy document (`MalformedPolicy`-style error on failure)
- An **empty** `policy` string is equivalent to deleting the policy
- Body size limit: 1 MiB

**Response**:
```json
{
  "policy": "{\"Version\":\"2012-10-17\",...}"
}
```

##### 4.11.3 Delete Bucket Policy

**URL**: `DELETE /api/buckets/{id}/policy`

**Required Permission**: bucket owner / admin with bucket access

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "policy": ""
}
```

#### 4.12 Bucket Logging Management

Manage the per-bucket **Server Access Logging** configuration. This shares the same configuration store as the S3 `?logging` sub-resource, so changes made through either are visible to both.

##### 4.12.1 Get Bucket Logging Configuration

**URL**: `GET /api/buckets/{id}/logging`

**Required Permission**: bucket owner / admin with bucket access

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response** (200 OK; a bucket without a configuration returns `enabled: false`):
```json
{
  "enabled": true,
  "targetBucket": "log-bucket",
  "targetPrefix": "s3-access/",
  "loggingType": "Standard",
  "objectRollTime": 5,
  "partitionDateSource": "DeliveryTime",
  "filter": {
    "Key": {
      "FilterRules": [
        {"Name": "prefix", "Value": "test/"}
      ]
    }
  }
}
```

##### 4.12.2 Put Bucket Logging Configuration

**URL**: `PUT /api/buckets/{id}/logging`

**Required Permission**: bucket owner / admin with bucket access

**Request Header**:
```http
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body**:
```json
{
  "targetBucket": "log-bucket",
  "targetPrefix": "s3-access/",
  "loggingType": "Standard",
  "objectRollTime": 5,
  "partitionDateSource": "DeliveryTime",
  "filter": {
    "Key": {
      "FilterRules": [
        {"Name": "prefix", "Value": "test/"}
      ]
    }
  }
}
```

**Description**:
- `targetBucket` is required and must exist
- The target must not be the source bucket, must not itself have logging, must not be encrypted, and must not be requester-pays
- `loggingType` must be `Standard` or `Journal`; `partitionDateSource` must be `DeliveryTime` or `EventTime`
- The log bucket must have a bucket policy authorizing the logging service (enforced at delivery time; see the [Bucket Logging documentation](bucketlogging.md))

**Response**: `{"status": "ok"}`

##### 4.12.3 Delete Bucket Logging Configuration

**URL**: `DELETE /api/buckets/{id}/logging`

**Required Permission**: bucket owner / admin with bucket access

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**: `{"status": "ok"}`

### 5. Object Management

#### 5.1 List Objects in Bucket

**URL**: `GET /api/buckets/:id-or-name/objects`

**Request Parameters**:
- `page` (optional): Page number, default 1
- `pageSize` (optional): Number per page, default 20, max 100
- `sortBy` (optional): Sort field, default `created_at`
- `sortOrder` (optional): Sort order, `asc` or `desc`, default `desc`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "objects": [
    {
      "id": "1",
      "bucketId": "1",
      "policyId": "1",
      "objectName": "test.txt",
      "size": 1024,
      "crc": "abc123",
      "writeTime": "2023-01-01 12:00:00",
      "status": "completed",
      "createdAt": "2023-01-01 12:00:00"
    }
  ],
  "total": 1,
  "page": 1,
  "pageSize": 20
}
```

#### 5.2 Delete Object

**URL**: `DELETE /api/buckets/:id-or-name/objects/:name`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "message": "object deleted successfully"
}
```

#### 5.3 Generate Presigned URL

**URL**: `POST /api/buckets/:id-or-name/s3-presigned-url`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Request**:
```json
{
  "method": "PUT",
  "bucketId": "1",
  "objectName": "test.txt",
  "contentType": "text/plain",
  "host": "127.0.0.1"
}
```

**Response**:
```json
{
  "url": "http://127.0.0.1:8901/mybucket/test.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&...",
  "host": "127.0.0.1:8901"
}
```

**Note**: The generated presigned URL is valid for 5 minutes.

### 6. Group Management

#### 6.1 List Groups

**URL**: `GET /api/groups`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "groups": [
    {
      "id": "1",
      "name": "default",
      "defaultPolicyId": "1",
      "createdAt": "2023-01-01 12:00:00"
    }
  ],
  "total": 1
}
```

**Notes**:
- Super admins see all groups plus a virtual "Super Admin Group" (id=0)
- Group admins see their own group plus groups from ACL-accessible buckets
- Regular users see their own group plus groups from ACL-accessible buckets

#### 6.2 Get Group

**URL**: `GET /api/groups/:id`

#### 6.3 Create Group

**URL**: `POST /api/groups`

**Request**:
```json
{
  "name": "engineering",
  "defaultPolicyId": 1
}
```

`defaultPolicyId` must reference a policy visible to the caller (global or own
group); otherwise the request is rejected. group_admin may set its own group's
default policy.

#### 6.4 Update Group

**URL**: `PUT /api/groups/:id`

**Request**:
```json
{
  "name": "engineering-v2",
  "defaultPolicyId": 2
}
```

Same `defaultPolicyId` visibility rule applies.

#### 6.5 Delete Group

**URL**: `DELETE /api/groups/:id`

Returns `409` if any storage policy still belongs to the group. Delete or reassign those policies first.

### 7. Node Management

#### 7.1 Get Cluster Node Status

**URL**: `GET /api/node/status`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "nodes": [
    {
      "id": "1",
      "name": "node1",
      "ip": "127.0.0.1",
      "port": 7946,
      "status": "active",
      "disks": [
        {
          "path": "/disk1",
          "weight": 1,
          "totalCapacity": 107374182400,
          "usedCapacity": 53687091200
        }
      ]
    }
  ]
}
```

#### 7.2 Get Node Status

**URL**: `GET /api/node-status`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "success": true,
  "statuses": [
    {
      "nodeName": "node1",
      "status": "active",
      "operator": 1,
      "lastUpdateAt": "2025-01-01 12:00:00"
    },
    {
      "nodeName": "node2",
      "status": "decommission",
      "operator": 1,
      "lastUpdateAt": "2025-01-01 12:05:00"
    }
  ]
}
```

**Note**: The response key is `statuses` (array). When there are no records, the array is `[]` (never `null`).

#### 7.2.1 Get Node Startup Config Snapshot

**URL**: `GET /api/node/config/:nodeName`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Required role**: `super_admin` (other roles get `403 Forbidden`).

**Response**:
```json
{
  "success": true,
  "nodeName": "node1",
  "configYaml": "cluster:\n  name: mycluster\n  db:\n    password: \"******\"\n  ...",
  "maskedFields": ["accesskey", "bucket_key", "client_key", "password", "private_key", "secret", "secretkey", "token"]
}
```

**Semantics**:

- The snapshot is captured **when the node process starts** (`config.yaml` as loaded). It is **not** re-read from disk, so editing `config.yaml` after startup does not change what this endpoint returns — it reflects the configuration the node is actually running with.
- The snapshot is **masked**: values of sensitive keys (`password`, `secret`, `token`, `secretkey`, `accesskey`, `private_key`, `client_key`, `bucket_key`) are replaced with `"******"`. `maskedFields` lists the keys that were masked.
- The snapshot **only exists inside the process that loaded the config**, but a request for **any other node is proxied** to that node's admin API (the caller's bearer token is forwarded, and the peer re-verifies `super_admin`). The console can therefore show every online node's startup config from a single page.
- `404 Not Found` means the requested node is not an online cluster member (or is unreachable by name); `502 Bad Gateway` means the node is known but its admin API could not be reached.
- `configYaml` is `""` when the node was started without a config file.
- The startup snapshot includes the `logging` configuration. Runtime logging is configured in `config.yaml` only; there is no Admin API to modify it, and changes take effect after restarting the node. See the [Runtime Logging documentation](logging.md).

**Error responses**:

| Status | Meaning |
|---|---|
| `401 Unauthorized` | Missing/invalid credentials. |
| `403 Forbidden` | Authenticated but not a super admin. |
| `404 Not Found` | The requested node is not an online cluster member. |
| `502 Bad Gateway` | The node is known but its admin API is unreachable. |
| `405 Method Not Allowed` | Non-GET method. |

#### 7.3 Update Node Status

**URL**: `PUT /api/node-status/:nodeName`

**Request**:
```json
{
  "status": "decommission"
}
```

**Values** (requires `super_admin` role):

| Status | Meaning |
|---|---|
| `active` | Normal operation — the node is writable. Restoring `active` is guarded by a transaction (`ActivateNodeIfSafe`): it is rejected with `409 Conflict` if the node is `removed` or has a pending/running decommission task. |
| `taint` | Temporarily prevent new data writes (e.g. disk full). |
| `decommission` | Node is being drained (decommission in progress). |
| `removed` | Data has been migrated off — the node is **irreversibly** excluded from writes (the ring also keeps it non-writable). Setting `removed` cannot be undone by setting `active`; use the forget flow (7.5) to let the node rejoin as a fresh member. |

#### 7.4 Cluster Balance Snapshot

**URL**: `GET /api/balance`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "success": true,
  "referenceUsage": 62.5,
  "deviation": 8.2,
  "eligibleCount": 6,
  "needsRebalance": true
}
```

**Note**: Uses the same computation as the rebalance task (`ComputeBalance`), including the same taint/removed exclusion, so the frontend never computes balance locally.

#### 7.5 Forget a Node (delete node status record)

**URL**: `DELETE /api/node-status/:nodeName`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "success": true
}
```

**Rules**:
- Requires `super_admin` role.
- Only a node whose status is `removed` can be forgotten — `active`/`taint`/`decommission` are rejected with `400 Bad Request`.
- The operation deletes the `node_status` row, clears the local ring's `removed`/`taint` flags, and broadcasts `forgot` to all peers, so the node can rejoin the cluster as a fresh member.

#### 7.6 Get Local Node Status (internal)

**URL**: `GET /api/node/mystatus/internal`

**Note**: No authentication required. Used by the rebalance task (running in the leader's background without an admin token) to fetch each peer's per-disk usage. Response body is the same as `GET /api/node/mystatus`.

#### 7.7 Clear Node Cache

**URL**: `POST /api/cache/clear-nodes`

Clears the in-memory config caches (user / policy / bucket / group / notification) on the selected nodes. The server fans out to each selected node's local `/cache/clear` endpoint, so the browser never needs cross-node reachability.

**Required role**: `super_admin`.

**Request**:
```json
{
  "nodes": ["node1", "node2"],
  "types": ["user", "policy"]
}
```
- `nodes` (optional): node names to clear. Omit/empty = all online nodes.
- `types` (optional): a subset of `user` | `policy` | `bucket` | `group` | `notification` | `all`. Omit/empty = `all`. `all` expands to every type.
- `type` (optional, legacy): a single cache type; used only when `types` is empty.

**Response**:
```json
{
  "success": true,
  "types": ["user", "policy"],
  "results": [
    { "node": "node1", "ok": true },
    { "node": "node2", "ok": true },
    { "node": "nope", "ok": false, "message": "unknown node" }
  ]
}
```
- Per-node outcome is reported in `results`; unknown nodes or unreachable peers appear as `ok: false`.
- Invalid `type` → `400`. Non-`super_admin` → `403`. Non-`POST` → `405`.

### 8. Health Check

**URL**: `GET /api/health`

**Response**:
```json
{
  "status": "healthy"
}
```

**Note**: This interface does not require authentication and is used for monitoring system health status.

### 9. KMS Management

KMS (Key Management Service) provides integration with external key management services. Currently supports the KMIP (Key Management Interoperability Protocol) standard (KMIP 1.2+), with future support planned for AWS KMS, Azure Key Vault, GCP KMS, and HashiCorp Vault. It enables SSE-KMS (Server-Side Encryption with KMS-Managed Keys) as an additional encryption mode.

The system supports configuring multiple KMS services simultaneously. Each KMS service has a unique name, and KMS keys are associated with a specific KMS service via `kmsConfigId`.

> **Note**: KMS management is role-aware. KMS configuration endpoints require `super_admin` role. KMS key management (create/delete/rotate) requires `super_admin` or `group_admin` (for their own group's keys). All authenticated users can view keys and check KMS health.

#### 9.1 Get Primary KMS Configuration (Legacy)

**URL**: `GET /api/kms/config`

**Note**: This is the legacy endpoint for backward compatibility. It returns the primary (first active) KMS configuration. Use `GET /api/kms/configs` to list all configurations.

**Required Role**: `super_admin`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "id": "1",
  "name": "primary-kms",
  "description": "Primary KMS server",
  "endpoint": "192.168.1.100:5696",
  "provider": "kmip",
  "username": "admin",
  "password": "****",
  "clientCert": "****",
  "clientKey": "****",
  "caCert": "****",
  "timeout": 10,
  "healthCheckInterval": 30,
  "allowDegradedReads": false,
  "createdAt": "2026-01-01 12:00:00",
  "updatedAt": "2026-01-01 12:00:00"
}
```

**Response Fields**:

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | KMS config ID |
| `name` | string | Friendly config name |
| `description` | string | Config description |
| `endpoint` | string | KMS server address (host:port) |
| `provider` | string | KMS provider type (`kmip`, future: `aws`, `azure`, `gcp`, `vault`) |
| `username` | string | KMS auth username (for KMIP provider) |
| `password` | string | KMS auth password (for KMIP provider) |
| `clientCert` | string | TLS client certificate PEM content |
| `clientKey` | string | TLS client key PEM content |
| `caCert` | string | CA certificate PEM content |
| `timeout` | int | KMS request timeout in seconds |
| `healthCheckInterval` | int | Health check interval in seconds |
| `allowDegradedReads` | bool | Allow reads with expired BK cache when KMS is offline |
| `createdAt` | string | Creation timestamp |
| `updatedAt` | string | Last update timestamp |

**Error Responses**:
- 200: Returns `{"message": "no KMS config configured"}` if no config exists

#### 9.2 Update KMS Configuration

**URL**: `PUT /api/kms/config`

**Required Role**: `super_admin`

**Request Header**:
```http
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body**:
```json
{
  "endpoint": "192.168.1.100:5696",
  "provider": "kmip",
  "username": "admin",
  "password": "secret",
  "clientCert": "-----BEGIN CERTIFICATE-----\n...",
  "clientKey": "-----BEGIN PRIVATE KEY-----\n...",
  "caCert": "-----BEGIN CERTIFICATE-----\n...",
  "timeout": 10,
  "healthCheckInterval": 30,
  "allowDegradedReads": false
}
```

**Request Fields**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `endpoint` | string | Yes | KMS server address (host:port) |
| `provider` | string | No | KMS provider type (`kmip`, future: `aws`, `azure`, `gcp`, `vault`; default: `kmip`) |
| `providerConfig` | object | No | Provider-specific configuration as JSON object |
| `username` | string | No | KMS auth username (for KMIP provider) |
| `password` | string | No | KMS auth password (for KMIP provider) |
| `clientCert` | string | No | TLS client certificate PEM content |
| `clientKey` | string | No | TLS client key PEM content |
| `caCert` | string | No | CA certificate PEM content |
| `timeout` | int | No | KMS request timeout in seconds (default: 10) |
| `healthCheckInterval` | int | No | Health check interval in seconds (default: 30) |
| `allowDegradedReads` | bool | No | Allow reads with expired cache when KMS is offline (default: false) |

**Note**: The connection is tested before saving. If the test fails, the configuration is not saved.

**Response**:
```json
{
  "message": "KMS config updated successfully"
}
```

**Error Responses**:
- 200: `{"error": "connection test failed: ..."}` if the KMS endpoint is unreachable
- 200: `{"warning": "config saved but reconnect failed: ..."}` if saved but reconnect failed

#### 9.3 List KMS Configs

**URL**: `GET /api/kms/configs`

**Required Role**: `super_admin`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Query Parameters**:
- `includeInactive` (optional): Set to `true` to include inactive (soft-deleted) configs

**Response**:
```json
{
  "configs": [
    {
      "id": "1",
      "name": "primary-kms",
      "description": "Primary KMS server",
      "provider": "kmip",
      "endpoint": "192.168.1.100:5696",
      "username": "admin",
      "password": "****",
      "clientCert": "****",
      "clientKey": "****",
      "caCert": "****",
      "timeout": 10,
      "healthCheckInterval": 30,
      "allowDegradedReads": false,
      "createdAt": "2026-01-01 12:00:00",
      "updatedAt": "2026-01-01 12:00:00"
    }
  ],
  "total": 1
}
```

#### 9.4 Create KMS Config

**URL**: `POST /api/kms/configs`

**Required Role**: `super_admin`

**Request Header**:
```http
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body**:
```json
{
  "name": "my-kms",
  "description": "My KMS server",
  "endpoint": "192.168.1.100:5696",
  "provider": "kmip",
  "username": "admin",
  "password": "secret",
  "clientCert": "-----BEGIN CERTIFICATE-----\n...",
  "clientKey": "-----BEGIN PRIVATE KEY-----\n...",
  "caCert": "-----BEGIN CERTIFICATE-----\n...",
  "timeout": 10,
  "healthCheckInterval": 30,
  "allowDegradedReads": false
}
```

**Request Fields**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Unique config name |
| `description` | string | No | Config description |
| `endpoint` | string | Yes | KMS server address (host:port) |
| `provider` | string | No | KMS provider type (`kmip`, default: `kmip`) |
| `providerConfig` | object | No | Provider-specific configuration as JSON object |
| `username` | string | No | KMS auth username |
| `password` | string | No | KMS auth password |
| `clientCert` | string | No | TLS client certificate PEM content |
| `clientKey` | string | No | TLS client key PEM content |
| `caCert` | string | No | CA certificate PEM content |
| `timeout` | int | No | KMS request timeout in seconds (default: 10) |
| `healthCheckInterval` | int | No | Health check interval in seconds (default: 30) |
| `allowDegradedReads` | bool | No | Allow reads with expired cache when KMS is offline (default: false) |

**Note**: The connection is tested before saving. If the test fails, the configuration is not saved.

**Response**:
```json
{
  "message": "KMS config created successfully",
  "id": "1"
}
```

#### 9.5 Get KMS Config by ID

**URL**: `GET /api/kms/configs/{id}`

**Required Role**: `super_admin`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "id": "1",
  "name": "my-kms",
  "description": "My KMS server",
  "provider": "kmip",
  "endpoint": "192.168.1.100:5696",
  "username": "admin",
  "password": "****",
  "clientCert": "****",
  "clientKey": "****",
  "caCert": "****",
  "timeout": 10,
  "healthCheckInterval": 30,
  "allowDegradedReads": false,
  "createdAt": "2026-01-01 12:00:00",
  "updatedAt": "2026-01-01 12:00:00"
}
```

**Error Responses**:
- 200: `{"error": "KMS config not found"}` if the config does not exist

#### 9.6 Update KMS Config by ID

**URL**: `PUT /api/kms/configs/{id}`

**Required Role**: `super_admin`

**Request Header**:
```http
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body** (all fields optional — only specified fields are updated):
```json
{
  "name": "my-kms-updated",
  "description": "Updated description",
  "endpoint": "192.168.1.101:5696",
  "timeout": 15
}
```

**Response**:
```json
{
  "message": "KMS config updated successfully"
}
```

#### 9.7 Delete KMS Config

**URL**: `DELETE /api/kms/configs/{id}`

**Required Role**: `super_admin`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Error Responses**:
- `409 Conflict`: `{"error": "cannot delete KMS config: N key(s) still reference this config"}` if the config still has key references
- `500 Internal Server Error`: other delete failures
- `200 OK`: `{"message": "KMS config deleted successfully"}` on success

**Note**: Before deleting a KMS config, all KMS keys referencing it must be deleted or migrated to another config.

#### 9.8 Test KMS Connection (Legacy)

**URL**: `POST /api/kms/config/test`

**Required Role**: `super_admin`

**Request Header**:
```http
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body**:
```json
{
  "endpoint": "192.168.1.100:5696",
  "provider": "kmip",
  "username": "admin",
  "password": "secret",
  "clientCert": "-----BEGIN CERTIFICATE-----\n...",
  "clientKey": "-----BEGIN PRIVATE KEY-----\n...",
  "caCert": "-----BEGIN CERTIFICATE-----\n...",
  "timeout": 10
}
```

**Response**:
```json
{
  "success": true,
  "message": "KMS connection test successful"
}
```

**Error Responses**:
- 200: `{"success": false, "message": "..."}` if the connection test fails

#### 9.9 Check KMS Health

**URL**: `GET /api/kms/config/health`

**Required Role**: Any authenticated user (returns only online/offline status)

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "status": "online",
  "provider": "kmip",
  "endpoint": "192.168.1.100:5696",
  "lastCheck": "2026-01-01 12:00:00"
}
```

**Response Fields**:

| Field | Type | Description |
|-------|------|-------------|
| `status` | string | `online` or `offline` |
| `provider` | string | KMS provider type (`kmip`, future: `aws`, `azure`, `gcp`, `vault`) |
| `endpoint` | string | KMS server address |
| `lastCheck` | string | Last health check timestamp |

#### 9.10 List KMS Keys

**URL**: `GET /api/kms/keys`

**Required Role**: `super_admin` (sees all keys, optional `groupId` filter), `group_admin`/`user` (sees global + own group keys)

**Request Parameters**:
- `page` (optional): Page number, default 1
- `pageSize` (optional): Number per page, default 20, max 100
- `groupId` (optional, super_admin only): Filter by group ID
- `showRetired` (optional, super_admin only): Set to `true` to include retired keys in the results (default: `false`)

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "keys": [
    {
      "id": "1",
      "kmsConfigId": "1",
      "keyId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "alias": "my-cmk",
      "description": "My first CMK",
      "provider": "kmip",
      "groupId": "0",
      "groupName": "",
      "status": "enabled",
      "createdAt": "2026-01-01 12:00:00",
      "updatedAt": "2026-01-01 12:00:00"
    },
    {
      "id": "2",
      "keyId": "f6e5d4c3-b2a1-0987-6543-210fedcba987",
      "alias": "my-cmk (rotated 2026-08-06 14:30:00)",
      "description": "My first CMK",
      "provider": "kmip",
      "groupId": "0",
      "groupName": "",
      "status": "retired",
      "retiredAt": "2026-08-06 14:30:00",
      "createdAt": "2026-01-01 12:00:00",
      "updatedAt": "2026-08-06 14:30:00"
    }
  ],
  "total": 2
}
```

**Response Fields**:

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Database ID |
| `keyId` | string | KMS Key Unique Identifier |
| `alias` | string | User-friendly alias for the key |
| `description` | string | Optional description |
| `provider` | string | Provider type (`kmip`, future: `aws`, `azure`, `gcp`, `vault`) |
| `groupId` | string | Group ID: "0"=global key, >"0"=group key |
| `groupName` | string | Group display name (empty for global keys) |
| `status` | string | Key status: `enabled`, `disabled`, `retired`, `pre-active`, `compromised`, or `destroyed` |
| `retiredAt` | string | Retirement timestamp (present only when `status` is `retired`) |
| `createdAt` | string | Creation timestamp |
| `updatedAt` | string | Last update timestamp |

#### 9.11 Create KMS Key

**URL**: `POST /api/kms/keys`

**Required Role**: `super_admin` (can create any group's key), `group_admin` (can only create keys in their own group)

**Request Header**:
```http
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body**:
```json
{
  "alias": "my-cmk",
  "description": "My first Customer Master Key"
}
```

**Request Fields**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `alias` | string | Yes | User-friendly alias for the key |
| `description` | string | No | Optional description |
| `groupId` | string | No | Group ID: "0"=global key (super_admin only), omit for group_admin to auto-assign |
| `kmsConfigId` | string | No | KMS config ID to use (optional, defaults to primary config) |

**Response**:
```json
{
  "id": "1",
  "kmsConfigId": "1",
  "keyId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "alias": "my-cmk",
  "description": "My first Customer Master Key",
  "provider": "kmip",
  "groupId": "0",
  "groupName": "",
  "status": "enabled",
  "createdAt": "2026-01-01 12:00:00",
  "updatedAt": "2026-01-01 12:00:00"
}
```

**Error Responses**:
- 400 Bad Request: Missing `alias`
- 403 Forbidden: Insufficient permissions
- 503 Service Unavailable: KMS client not initialized

#### 9.12 Get KMS Key

**Required Role**: Any authenticated user (only sees keys visible to their role)

**URL**: `GET /api/kms/keys/{keyId}`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "id": "1",
  "kmsConfigId": "1",
  "keyId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "alias": "my-cmk",
  "description": "My first Customer Master Key",
  "provider": "kmip",
  "groupId": "0",
  "groupName": "",
  "status": "enabled",
  "createdAt": "2026-01-01 12:00:00",
  "updatedAt": "2026-01-01 12:00:00"
}
```

**Error Responses**:
- 404 Not Found: Key does not exist

#### 9.13 Update KMS Key

**Required Role**: `super_admin` (any key), `group_admin` (own group keys only)

**URL**: `PUT /api/kms/keys/{keyId}`

**URL Parameters**:
- `keyId`: Database ID of the KMS key

**Request Header**:
```http
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body**:
```json
{
  "status": "disabled",
  "description": "Updated description"
}
```

**Request Fields**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `status` | string | No | New key status: `enabled` or `disabled` (note: `retired` status can only be set by key rotation) |
| `description` | string | No | Updated description |

**Note**: When `status` is set to `disabled`, the key is revoked in KMS. When set to `enabled`, the key is re-activated.

**Response**:
```json
{
  "id": "1",
  "keyId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "alias": "my-cmk",
  "description": "Updated description",
  "provider": "kmip",
  "groupId": "0",
  "groupName": "",
  "status": "disabled",
  "createdAt": "2026-01-01 12:00:00",
  "updatedAt": "2026-01-01 12:00:00"
}
```

#### 9.14 Delete KMS Key

**Required Role**: `super_admin` (any key), `group_admin` (own group keys only)

**URL**: `DELETE /api/kms/keys/{keyId}`

**URL Parameters**:
- `keyId`: Database ID of the KMS key

**Request Header**:
```http
Authorization: Bearer <token>
```

**Note**: The key cannot be deleted if it is currently in use by one or more buckets (the check is performed before deletion). If the key has no references, the database row is deleted **regardless of whether the KMS client connection is available** — the KMS-side key deletion is best-effort, and a key orphaned on the KMS side (e.g. KMS service was down) is cleaned up out-of-band.

**Response**:
```json
{
  "message": "KMS key deleted"
}
```

**Error Responses**:
- 409 Conflict: Key is in use by one or more buckets
- 404 Not Found: Key does not exist

#### 9.15 Rotate KMS Key

**Required Role**: `super_admin` (any key), `group_admin` (own group keys only)

**URL**: `POST /api/kms/keys/{keyId}/rotate`

**URL Parameters**:
- `keyId`: Database ID of the KMS key

**Request Header**:
```http
Authorization: Bearer <token>
```

**Note**: Rotation creates a new version of the CMK in KMS. For the KMIP provider, this uses the `ReKey` operation. Existing objects encrypted with the previous key version remain readable. The old key's alias is updated with a timestamp suffix (e.g., `my-cmk (rotated 2026-08-06 14:30:00)`) and its status is set to `retired`. The new key inherits the original alias.

**Response**:
```json
{
  "message": "KMS key rotated successfully",
  "newKey": {
    "id": "2",
    "kmsConfigId": "1",
    "keyId": "b2c3d4e5-f6a7-8901-bcde-f123456789ab",
    "alias": "my-cmk",
    "description": "My first Customer Master Key",
    "provider": "kmip",
    "groupId": "0",
    "groupName": "",
    "status": "enabled",
    "createdAt": "2026-08-06 14:30:00",
    "updatedAt": "2026-08-06 14:30:00"
  }
}
```

**Error Responses**:
- 404 Not Found: Key does not exist
- 503 Service Unavailable: KMS client not initialized

### 10. Iceberg Lakehouse Management

The Iceberg lakehouse control plane is exposed under `/api/iceberg/admin/...`. All endpoints require authentication (`Authorization: Bearer <token>`), except the Iceberg REST catalog itself (see below). The REST catalog (`/api/iceberg/{catalog}/v1/...`) is a full implementation of the Iceberg v1 REST spec — see the [Lakehouse Documentation](lakehouse.md).

#### 10.1 Iceberg Status

**URL**: `GET /api/iceberg/admin/status`

Returns whether the Iceberg feature is enabled (cluster-wide).

**Response**:
```json
{
  "enabled": true
}
```

#### 10.2 Iceberg Config

**URL**: `GET /api/iceberg/admin/config`

**Response**:
```json
{
  "enabled": true,
  "warehouse_bucket": "lakehouse",
  "default_namespace": "default",
  "idempotency_retention_days": 7,
  "orphan_grace_period_hours": 168
}
```

**URL**: `PUT /api/iceberg/admin/config`

Updates the cluster-wide Iceberg configuration. All fields are optional.

**Request**:
```json
{
  "enabled": true,
  "warehouse_bucket": "lakehouse",
  "default_namespace": "default",
  "idempotency_retention_days": 7,
  "orphan_grace_period_hours": 72
}
```

#### 10.3 Enable / Disable Iceberg

**URL**: `POST /api/iceberg/admin/enable`

Enables Iceberg cluster-wide and **auto-creates the warehouse bucket** if it does not exist (owned by the enabling user).

**Response**:
```json
{
  "status": "ok",
  "message": "iceberg enabled"
}
```

**URL**: `POST /api/iceberg/admin/disable`

Disables Iceberg cluster-wide.

**Response**:
```json
{
  "status": "ok",
  "message": "iceberg disabled"
}
```

#### 10.4 Catalog Management (multi-catalog)

##### 10.4.1 List Catalogs

**URL**: `GET /api/iceberg/admin/catalogs`

Returns the catalogs the logged-in user may access (owned catalogs + catalogs whose warehouse bucket the user can read).

**Response**:
```json
{
  "catalogs": [
    {
      "name": "default",
      "warehouse": "s3://lakehouse/",
      "owner_id": 1,
      "status": "ACTIVE",
      "properties": {},
      "created_at": "2026-08-01 10:00:00"
    }
  ]
}
```

##### 10.4.2 Get Catalog

**URL**: `GET /api/iceberg/admin/catalogs/{name}`

##### 10.4.3 Create Catalog

**URL**: `POST /api/iceberg/admin/catalogs`

**Request**:
```json
{
  "name": "analytics",
  "warehouse": "s3://analytics-wh/",
  "properties": {}
}
```

Notes:
- Catalog names: lowercase `^[a-zA-Z][a-zA-Z0-9_-]{0,63}$`.
- The warehouse must be an `s3://` URI on a bucket the user can **write**.
- A deleted catalog name is never reused.

##### 10.4.4 Delete Catalog

**URL**: `DELETE /api/iceberg/admin/catalogs/{name}`

Only the owner (or `super_admin`) may delete. Refuses if the catalog still has namespaces. Soft-delete lifecycle: `ACTIVE` → `DELETING` → `DELETED`.

#### 10.5 Namespace Management

##### 10.5.1 List Namespaces

**URL**: `GET /api/iceberg/admin/namespaces?catalog=<catalog>`

**Response**:
```json
{
  "catalog": "lakehouse",
  "namespaces": [
    {
      "name": "sales",
      "id": 1,
      "location": "s3://lakehouse/sales",
      "catalog": "lakehouse",
      "table_count": 3
    }
  ]
}
```

#### 10.6 Table Management

##### 10.6.1 List Tables

**URL**: `GET /api/iceberg/admin/tables?namespace=<ns>&catalog=<catalog>`

Returns tables with derived info from the head metadata: size (cumulative added-files size), snapshot count, snapshot id, head generation, metadata location, last updated.

**Response**:
```json
{
  "catalog": "lakehouse",
  "namespace": "sales",
  "tables": [
    {
      "name": "orders",
      "namespace": "sales",
      "table_id": 1,
      "table_uuid": "abc-123",
      "location": "s3://lakehouse/sales/orders",
      "metadata_location": "s3://lakehouse/sales/orders/metadata/.../....metadata.json",
      "head_generation": 5,
      "snapshot_id": 100,
      "snapshot_count": 5,
      "size": 102400,
      "metadata_version": 0,
      "last_updated_ms": 1754025600000
    }
  ]
}
```

##### 10.6.2 Get Table

**URL**: `GET /api/iceberg/admin/tables/{name}?namespace=<ns>&catalog=<catalog>`

**Response**:
```json
{
  "name": "orders",
  "namespace": "sales",
  "catalog": "lakehouse",
  "table_id": 1,
  "table_uuid": "abc-123",
  "location": "s3://lakehouse/sales/orders",
  "metadata_location": "s3://lakehouse/sales/orders/metadata/.../....metadata.json"
}
```

##### 10.6.3 Get Table Schema

**URL**: `GET /api/iceberg/admin/tables/{name}/schema?namespace=<ns>&catalog=<catalog>`

Returns all schemas (with current schema id), partition specs, and format version. Nested types (struct/list/map) are rendered recursively.

**Response**:
```json
{
  "table": "orders",
  "namespace": "sales",
  "current-schema-id": 0,
  "schemas": [
    {
      "schema-id": 0,
      "fields": [
        {"id": 1, "name": "order_id", "type": "long", "required": true},
        {"id": 2, "name": "customer", "type": "string", "required": true}
      ]
    }
  ],
  "format-version": 2,
  "partition-specs": [
    {"spec-id": 0, "fields": []}
  ]
}
```

##### 10.6.4 Get Table Snapshots

**URL**: `GET /api/iceberg/admin/tables/{name}/snapshots?namespace=<ns>&catalog=<catalog>&page=<n>&page_size=<n>`

Server-side paginated snapshot history (newest first). Default `page=1`, `page_size=20` (max 1000).

**Response**:
```json
{
  "table": "orders",
  "namespace": "sales",
  "snapshots": [
    {
      "snapshot-id": 100,
      "timestamp-ms": 1754025600000,
      "sequence-number": 4,
      "summary": {"operation": "append"},
      "manifest-list": "s3://lakehouse/sales/orders/metadata/.../manifest-list.avro"
    }
  ],
  "refs": {"main": {"snapshot-id": 100}},
  "total": 5,
  "page": 1,
  "page_size": 20
}
```

##### 10.6.5 Get Table Commit History

**URL**: `GET /api/iceberg/admin/tables/{name}/commits?namespace=<ns>&catalog=<catalog>`

Returns the actual commit history from `iceberg_commits` (populated by the atomic head CAS).

**Response**:
```json
{
  "table": "orders",
  "namespace": "sales",
  "catalog": "lakehouse",
  "head_generation": 5,
  "commit_count": 5,
  "commits": [
    {
      "commit_id": "uuid",
      "attempt_id": "uuid",
      "head_generation": 5,
      "base_head_generation": 4,
      "base_metadata_location": "s3://.../00004.metadata.json",
      "metadata_location": "s3://.../00005.metadata.json",
      "writer_id": "storefs",
      "status": "committed",
      "created_at": "2026-08-01 10:00:00"
    }
  ]
}
```

#### 10.7 Storage Usage

**URL**: `GET /api/iceberg/admin/storage-usage?namespace=<ns>&catalog=<catalog>`

Returns storage usage per namespace (and optionally per table). `namespace` is optional — without it, all namespaces are scanned. Results may be marked `approximate` when the object scan exceeds 100,000 objects.

**Response**:
```json
{
  "namespaces": [
    {
      "namespace": "sales",
      "total_bytes": 204800,
      "total_files": 10,
      "tables": [
        {
          "table_name": "orders",
          "total_bytes": 102400,
          "total_files": 5,
          "data_bytes": 100000,
          "data_files": 3,
          "metadata_bytes": 2400,
          "metadata_files": 2
        }
      ],
      "approximate": false
    }
  ],
  "total_bytes": 204800,
  "total_files": 10,
  "approximate": false
}
```

#### 10.8 Lakehouse Maintenance

All maintenance operations are safe-by-design and support `dry_run` to preview before acting. See the [Lakehouse Documentation](lakehouse.md) for full semantics.

##### 10.8.1 Expire Snapshots

**URL**: `POST /api/iceberg/admin/tables/{name}/expire?namespace=<ns>&catalog=<catalog>`

**Request**:
```json
{
  "retain_last": 5,
  "dry_run": true
}
```

Expiration is refs-aware: it retains everything reachable from `main`/branches/tags plus the ancestor chain and the last `retain_last` snapshots. Only unreachable snapshots are candidates. When `dry_run` is false, the head is advanced atomically (CAS) and the expired manifest-lists are then deleted.

**Response**:
```json
{
  "table": "orders",
  "namespace": "sales",
  "dry_run": true,
  "candidates": [
    {"snapshot_id": 90, "sequence_number": 2, "timestamp_ms": 1754025600000, "operation": "append", "manifest_list": "s3://.../manifest-list.avro"}
  ],
  "count": 1,
  "deleted": []
}
```

##### 10.8.2 Remove Orphan Files

**URL**: `POST /api/iceberg/admin/tables/{name}/orphan?namespace=<ns>&catalog=<catalog>`

**Request**:
```json
{
  "dry_run": true
}
```

A candidate file must be (a) not reachable from any retained snapshot and (b) older than the orphan grace period (default 7 days). If the reachable set cannot be built, **nothing** is deleted (fail-closed).

**Response**:
```json
{
  "table": "orders",
  "namespace": "sales",
  "dry_run": true,
  "candidates": [
    {"key": "sales/orders/data/orphan.parquet", "size": 1024, "last_modified": "2026-07-20T10:00:00Z"}
  ],
  "count": 1,
  "total_size": 1024,
  "deleted": []
}
```

##### 10.8.3 Compact Metadata

**URL**: `POST /api/iceberg/admin/tables/{name}/compact-metadata?namespace=<ns>&catalog=<catalog>`

**Request**:
```json
{
  "dry_run": false
}
```

Rewrites the metadata chain to a single new immutable `metadata.json` and drops the old metadata-log files after the head CAS succeeds.

**Response**:
```json
{
  "table": "orders",
  "namespace": "sales",
  "dry_run": false,
  "chain": {"current_version": 0, "chain_length": 5, "oldest_timestamp_ms": 1754025600000, "newest_timestamp_ms": 1754112000000},
  "compacted": true,
  "deleted_old_metadata": 4
}
```

#### 10.9 Iceberg Query

**URL**: `POST /api/iceberg/admin/query`

Runs a real Parquet query (Arrow) over the table's current snapshot data files.

**Request**:
```json
{
  "sql": "SELECT order_id, customer FROM orders",
  "namespace": "sales",
  "table": "orders",
  "limit": 100
}
```

**Response**:
```json
{
  "columns": [
    {"name": "order_id", "type": "long"},
    {"name": "customer", "type": "string"}
  ],
  "rows": [
    {"order_id": 1, "customer": "alice"},
    {"order_id": 2, "customer": "bob"}
  ],
  "row_count": 2
}
```

#### 10.10 Iceberg REST Catalog (metadata endpoints)

The Iceberg REST catalog is exposed at `/api/iceberg/{catalog}/v1/...` on the same Admin port. It is a full implementation of the Iceberg v1 REST spec (namespaces, tables, views, config, create/commit/transaction, register, credentials, sign, and v2 scan planning). **Every route requires `Authorization: Bearer <token>` (including `GET /v1/config`), matching the global security requirement in the Iceberg OpenAPI; reads require READ on the catalog's warehouse bucket, writes require WRITE.** Unauthenticated → `401`, insufficient permission → `403`, both spec-shaped JSON (`type=NotAuthorizedException`). The only public route is `GET /api/iceberg/health` (a probe, not a spec endpoint).

| Operation | Method & Path |
|-----------|---------------|
| Health | `GET /api/iceberg/health` |
| Config | `GET /api/iceberg/{catalog}/v1/config` |
| List namespaces | `GET /api/iceberg/{catalog}/v1/namespaces` |
| Create namespace | `POST /api/iceberg/{catalog}/v1/namespaces` |
| Load namespace | `GET /api/iceberg/{catalog}/v1/namespaces/{ns}` |
| Namespace exists | `HEAD /api/iceberg/{catalog}/v1/namespaces/{ns}` |
| Drop namespace | `DELETE /api/iceberg/{catalog}/v1/namespaces/{ns}[?force=true]` |
| Update namespace properties | `POST /api/iceberg/{catalog}/v1/namespaces/{ns}/properties` |
| List tables | `GET /api/iceberg/{catalog}/v1/namespaces/{ns}/tables` |
| Create table | `POST /api/iceberg/{catalog}/v1/namespaces/{ns}/tables` |
| Load table | `GET /api/iceberg/{catalog}/v1/namespaces/{ns}/tables/{t}` |
| Table exists | `HEAD /api/iceberg/{catalog}/v1/namespaces/{ns}/tables/{t}` |
| Commit table | `POST /api/iceberg/{catalog}/v1/namespaces/{ns}/tables/{t}` |
| Drop table | `DELETE /api/iceberg/{catalog}/v1/namespaces/{ns}/tables/{t}[?purgeRequested=true]` |
| Rename table | `POST /api/iceberg/{catalog}/v1/tables/rename` |
| Register table | `POST /api/iceberg/{catalog}/v1/namespaces/{ns}/register` |
| Unregister table | `POST /api/iceberg/{catalog}/v1/namespaces/{ns}/tables/{t}/unregister` |
| Table credentials | `GET /api/iceberg/{catalog}/v1/namespaces/{ns}/tables/{t}/credentials` |
| Sign request | `POST /api/iceberg/{catalog}/v1/namespaces/{ns}/tables/{t}/sign` |
| Report metrics | `POST /api/iceberg/{catalog}/v1/namespaces/{ns}/tables/{t}/metrics` |
| Transaction commit | `POST /api/iceberg/{catalog}/v1/transactions/commit` |
| List views | `GET /api/iceberg/{catalog}/v1/namespaces/{ns}/views` |
| Create view | `POST /api/iceberg/{catalog}/v1/namespaces/{ns}/views` |
| Load view | `GET /api/iceberg/{catalog}/v1/namespaces/{ns}/views/{v}` |
| Replace view | `POST /api/iceberg/{catalog}/v1/namespaces/{ns}/views/{v}` |
| Drop view | `DELETE /api/iceberg/{catalog}/v1/namespaces/{ns}/views/{v}` |
| Rename view | `POST /api/iceberg/{catalog}/v1/views/rename` |
| Register view | `POST /api/iceberg/{catalog}/v1/namespaces/{ns}/register-view` |
| Scan planning | `POST /api/iceberg/{catalog}/v1/namespaces/{ns}/tables/{t}/plan` / `GET`/`DELETE /plan/{id}` / `POST /tasks` |

> There is no implicit catalog. Every catalog is created explicitly via the admin catalog endpoints (section 10.4) and pins its own warehouse root.

### 11. Bucket Fingerprint in Paths

Several bucket endpoints accept a **bucket reference** in the path that may be either the numeric bucket **ID** or the bucket **name**:

- `/api/buckets/{id}` and subresources: `GET`/`PUT`/`DELETE /api/buckets/{ref}` (bucket config)
- `/api/buckets/{ref}/acl` (`GET`/`PUT`)
- `/api/buckets/{ref}/policy` (`GET`/`PUT`/`DELETE`)
- `/api/buckets/{ref}/logging` (`GET`/`PUT`/`DELETE`)
- `/api/buckets/{ref}/notifications` and `/notifications/{nid}`
- `/api/buckets/{ref}/lifecycle`
- `/api/buckets/{ref}/objects`, `/objects/versions`, `/objects/check/incompleted`
- `/api/buckets/{ref}/multipart-uploads`

Resolution rules:
1. If the path segment is numeric and a bucket with that **ID** exists, it is used.
2. Otherwise the segment is treated as a bucket **name** and resolved via name lookup (this also handles all-numeric bucket names).

This change applies to: bucket config, ACL, policy, logging, notification, lifecycle, object listing/deletion/versions, and multipart upload listing endpoints. Endpoint paths in this document that previously showed `:id` now also accept a bucket name.

### 12. Object GC & Bucket Logging Configuration

Cluster-wide configuration for automatic Object GC (object/bucket garbage collection) and global S3 access-log delivery. **Super admin only.** This is separate from the explicit per-node **Storage Cleanup** task (`cleanup`); see Section 13.

#### 12.1 Object GC Configuration (Automatic Cleanup)

Controls the automatic Object GC services that reclaim stale, deleted, failed, or interrupted object fragments, and that physically delete soft-deleted buckets (after their objects are cleared). The scanner interval is shared by both services. These are background services, not the explicit Storage Cleanup task.

> The endpoint path `/api/object-cleanup/config` is kept for backward compatibility. Automatic Object GC waits 5 minutes after node startup before its first scan.

##### 12.1.1 Get Object GC Config

**URL**: `GET /api/object-cleanup/config`

**Required Permission**: `super_admin`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "interval": "1h0m0s",
  "grace_period": "24h0m0s",
  "pending_timeout": "48h0m0s"
}
```

| Field | Default | Meaning |
|-------|---------|---------|
| `interval` | `1h` | Cleanup scan period |
| `grace_period` | `24h` | Retention period for stale/deleted/failed/interrupted objects |
| `pending_timeout` | `48h` | Timeout before a `pending` object is treated as abandoned (must be greater than the retention period) |

##### 12.1.2 Update Object GC Config

**URL**: `PUT /api/object-cleanup/config`

**Required Permission**: `super_admin`

**Request Header**:
```http
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body** (partial update — omitted fields keep their current value; durations must be valid and positive):
```json
{
  "interval": "30m",
  "grace_period": "48h",
  "pending_timeout": "72h"
}
```

**Response**: `{"status": "ok"}`

#### 12.2 Global Bucket Logging Configuration

Global switch for delivering **S3 access logs** into a designated logging bucket, for all buckets that do not have their own per-bucket `?logging` configuration. Default off.

##### 12.2.1 Get Bucket Logging Config

**URL**: `GET /api/bucket-logging/config`

**Required Permission**: `super_admin`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "enabled": false,
  "logging_bucket": "s3-bucket-logging",
  "target_prefix": "s3-access/"
}
```

##### 12.2.2 Update Bucket Logging Config

**URL**: `PUT /api/bucket-logging/config`

**Required Permission**: `super_admin`

**Request Header**:
```http
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body** (partial update):
```json
{
  "enabled": true,
  "logging_bucket": "s3-bucket-logging",
  "target_prefix": "s3-access/"
}
```

**Description**:
- When `enabled` is `true`, `logging_bucket` is required
- The logging bucket must exist
- A per-bucket logging configuration always overrides this global setting for that bucket
- The log bucket must carry a policy authorizing the logging service (see the [Bucket Logging documentation](bucketlogging.md))

**Response**: `{"status": "ok"}`

### 13. Task Management

Tasks are asynchronous background maintenance operations (`repair`, `replacedisk`, `rebalance`, `decommission`, `cleanup`). The task system, task lifecycle, and each task type are documented in detail in [task.md](task.md); this section covers the REST API.

> **Permissions**: Creating `repair`/`replacedisk`/`rebalance`/`decommission`/`cleanup` tasks requires `super_admin`. `force-cancel` and `backfill_target` also require `super_admin`.
>
> The four non-cleanup maintenance task types (`repair`, `replacedisk`, `rebalance`, `decommission`) are cluster-wide singletons and are mutually exclusive with every maintenance task, including `cleanup`. `cleanup` tasks are cluster-wide mutually exclusive with non-cleanup maintenance tasks, but multiple `cleanup` tasks may run in parallel on different nodes (at most one cleanup per node). Conflicts return **`409 Conflict`**.

#### 13.1 List Task Types

**URL**: `GET /api/tasks/types`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "success": true,
  "types": [
    {
      "type": "repair",
      "description": "Repair damaged/missing fragments on a node",
      "paramsSchema": {}
    },
    {
      "type": "rebalance",
      "description": "Cluster capacity rebalance (runs on the leader)",
      "paramsSchema": {}
    },
    {
      "type": "decommission",
      "description": "Migrate all fragments off a node",
      "paramsSchema": {}
    },
    {
      "type": "cleanup",
      "description": "Clean old-boot migration targets or orphan fragments (default Apply; dryRun=true or unknown_report read-only)",
      "paramsSchema": {
        "type": "object",
        "properties": {
          "nodeName": { "type": "string" },
          "mode": { "type": "string", "enum": ["target_orphans", "fragment_orphans", "unknown_report"], "default": "target_orphans" },
          "dryRun": { "type": "boolean", "default": false }
        },
        "required": ["nodeName"]
      }
    }
  ]
}
```

#### 13.2 List Tasks

**URL**: `GET /api/tasks`

**Query Parameters**:
| Param | Description |
|---|---|
| `page` | Page number (default 1) |
| `pageSize` | Items per page (default 20) |
| `status` | Filter by status: `pending`/`running`/`completed`/`failed`/`cancelled` |
| `type` | Filter by task type |
| `nodeName` | Filter by execution node |
| `targetNode` | Return only the **most recent** `repair`/`replacedisk`/`decommission` task for the given target node (ORDER BY `created_at DESC, id DESC LIMIT 1`). Used by the NodeList page to show per-node task history. |

**Response**:
```json
{
  "success": true,
  "tasks": [
    {
      "id": "1234567890",
      "name": "decommission-node3-20260101-120000",
      "type": "decommission",
      "status": "running",
      "nodeName": "node1",
      "params": { "nodeName": "node3", "forceRestore": false },
      "output": "...",
      "errorMessage": "",
      "progress": 42,
      "createdAt": "2026-01-01 12:00:00",
      "startedAt": "2026-01-01 12:00:01",
      "completedAt": null
    }
  ],
  "total": 1,
  "page": 1
}
```

#### 13.3 Get Task Details

**URL**: `GET /api/tasks/:id`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "success": true,
  "task": {
    "id": "1234567890",
    "name": "rebalance-20260101-120000",
    "type": "rebalance",
    "status": "completed",
    "nodeName": "node1",
    "params": {},
    "output": "{\"phase\":\"completed\",\"totalPlanned\":120,\"migratedFiles\":120,\"migratedBytes\":4294967296,...}",
    "errorMessage": "",
    "progress": 100,
    "createdAt": "2026-01-01 12:00:00",
    "startedAt": "2026-01-01 12:00:01",
    "completedAt": "2026-01-01 12:05:00"
  }
}
```

#### 13.4 Create Task

**URL**: `POST /api/tasks`

**Request Header**:
```http
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body**:
```json
{
  "type": "decommission",
  "params": {
    "nodeName": "node3",
    "forceRestore": false
  }
}
```

**Task parameters by type**:

| Type | Params | Notes |
|---|---|---|
| `repair` | `node` (required), `disk` (optional) | Repair damaged/missing fragments on a node or disk. |
| `replacedisk` | `oldDiskPath`, `newDiskPath`, `nodeName` | Migrate data from an old disk to a new one. |
| `rebalance` | `dc` (optional string) | Balance disk occupancy across the cluster. Runs on the raft leader. `dc` limits both source and target disks to that DC; omit only when all nodes have no DC configured; `none` means unconfigured-DC nodes. |
| `decommission` | `nodeName` (required), `forceRestore` (bool, default false) | Migrate all fragments off a node. If the source node is **offline** and `forceRestore` is not `true`, the request is rejected with **`409 Conflict`** (rebuild from other nodes requires `forceRestore=true`). |
| `cleanup` | `nodeName` (required), `mode` (`target_orphans` default / `fragment_orphans` / `unknown_report`), `dryRun` (bool, default false) | Clean old-boot migration targets or orphan fragments on the target node. Default `dryRun=false` performs authorized deletion for `target_orphans` and `fragment_orphans`; `dryRun=true` is read-only; `unknown_report` is always report-only. Unknown/trailing fields and `apply` are rejected. |

**Create errors**:
- `400 Bad Request`: invalid params / strict cleanup params.
- `409 Conflict`: maintenance conflict (non-cleanup maintenance active anywhere, or another cleanup active on the same node); cleanup target node offline/decommission/removed; pending/running rebalance or unresolved `completed + topology_changed` rebalance intent (Resume Guard); uncertain resume coordination.
- `403 Forbidden`: non-`super_admin` creating a maintenance task.

**Response**:
```json
{
  "success": true,
  "task": {
    "id": "1234567890",
    "name": "decommission-node3-20260101-120000",
    "type": "decommission",
    "status": "pending",
    "nodeName": "node1",
    ...
  }
}
```

#### 13.5 Cancel Task

**URL**: `POST /api/tasks/:id/cancel`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "success": true,
  "message": "task cancelled"
}
```

**Behavior**: Cancellation of maintenance tasks first signals the worker and waits for confirmed worker exit before releasing the maintenance mutex; a timeout or unconfirmed exit is **not** treated as exit. If the execution node is `Unknown`/`Offline`, remote cancel fails closed and the task stays running; use `force-cancel` (13.6) only after confirming the node is unrecoverable. A cross-node cancel to a legacy pre-Step-2 node (instance-bound internal endpoint unavailable) fails closed with **`409 Conflict`** and does not fall back to the legacy cancel path. Unconfirmed worker exit also returns **`409 Conflict`**.

#### 13.6 Force-Cancel Task

**URL**: `POST /api/tasks/:id/force-cancel`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "success": true,
  "message": "task force-cancelled"
}
```

**Rules**:
- Requires `super_admin` role.
- Bypasses the node-liveness check (used when the execution node is offline/unknown and the maintenance mutex must be released).
- Still respects the task state machine: `completed`/`failed` are never overwritten.

#### 13.7 Delete Task

**URL**: `DELETE /api/tasks/:id`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "success": true
}
```

**Note**: A running task is cancelled before deletion, but only after worker exit is confirmed. Deletion returns **`409 Conflict`** if cancel/worker exit is unconfirmed, if the task is still active maintenance, or when deleting a `completed + topology_changed` rebalance record whose intent is still unresolved (protected history).

#### 13.8 Clean Up Old Tasks

**URL**: `POST /api/tasks/cleanup`

**Request Header**:
```http
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body**:
```json
{
  "days": 90
}
```

**Note**: Only terminal tasks are removed. `completed + topology_changed` rebalance records with an unresolved resume intent are retained (protected history), so the returned count may be lower than the number of old terminal rows.

**Response**:
```json
{
  "success": true,
  "message": "cleaned 5 old tasks"
}
```

#### 13.9 Backfill Target Node (historical data migration)

**URL**: `POST /api/tasks/backfill_target`

**Request Header**:
```http
Authorization: Bearer <token>
```

**Response**:
```json
{
  "success": true,
  "filled": 12,
  "blocked": 0
}
```

**Rules**:
- Requires `super_admin` role.
- Backfills the `target_node` column for historical `repair`/`replacedisk`/`decommission` tasks by parsing their `params` (idempotent — only fills rows where `target_node IS NULL`).
- `filled` = number of tasks updated; `blocked` = tasks whose params could not be parsed.

## Error Response Format

All error responses follow a uniform format:

```json
{
  "error": "error message"
}
```

Common HTTP status codes:

- 400 Bad Request: Invalid request parameters
- 401 Unauthorized: Unauthenticated or authentication failed
- 403 Forbidden: No permission
- 404 Not Found: Resource does not exist
- 500 Internal Server Error: Internal error

## Usage Examples

### Calling API with curl

```bash
# Login
curl -X POST http://127.0.0.1:7946/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin123"}'

# Get user list (using token from login)
curl -X GET http://127.0.0.1:7946/api/users \
  -H "Authorization: Bearer <token>"
```

### Calling API with JavaScript

```javascript
// Login
const response = await fetch('http://127.0.0.1:7946/api/auth/login', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    username: 'admin',
    password: 'admin123'
  })
});

const data = await response.json();
const token = data.token;

// Get user list
const usersResponse = await fetch('http://127.0.0.1:7946/api/users', {
  headers: {
    'Authorization': `Bearer ${token}`
  }
});

const usersData = await usersResponse.json();
console.log(usersData.users);
```

