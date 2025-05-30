This document provides information about the available API endpoints in the Beats platform.

## Authentication

### Login

- **URL**: `/api/auth/login`

- **Method**: `POST`

- **Description**: Authenticates a user and creates a session

- **Request Body**:

  ```json
  {
    "username": "string",
    "password": "string"
  }
  ```

- **Success Response**:

  - **Code**: 200

  - **Content**:

    ```json
    {
      "success": true,
      "user": {
        "id": "string",
        "username": "string",
        "displayName": "string",
        "email": "string",
        "emailVerified": boolean,
        "plan": "string",
        "trackCount": number
      }
    }
    ```

- **Error Response**:

  - **Code**: 401

  - **Content**:

    ```json
    {
      "error": "Authentication failed",
      "message": "Invalid username or password"
    }
    ```

### Logout

- **URL**: `/api/auth/logout`

- **Method**: `POST`

- **Description**: Logs out the current user by destroying their session

- **Success Response**:

  - **Code**: 200

  - **Content**:

    ```json
    {
      "success": true,
      "message": "Logged out successfully"
    }
    ```

### Get Session

- **URL**: `/api/auth/session`

- **Method**: `GET`

- **Description**: Returns information about the current user's session

- **Success Response**:

  - **Code**: 200

  - **Content**:

    ```json
    {
      "authenticated": true,
      "user": {
        "id": "string",
        "username": "string",
        "displayName": "string",
        "email": "string",
        "emailVerified": boolean,
        "bio": "string",
        "profileImage": "string",
        "website": "string",
        "socialLinks": {
          "twitter": "string",
          "instagram": "string",
          "soundcloud": "string"
        },
        "trackCount": number,
        "followerCount": number,
        "followingCount": number,
        "plan": "string",
        "theme": {
          "primaryColor": "string",
          "backgroundColor": "string",
          "textColor": "string",
          "fontFamily": "string"
        },
        "lastLoginAt": "string"
      },
      "expiresAt": "string"
    }
    ```

  - **Not Authenticated**:

    ```json
    {
      "authenticated": false,
      "message": "Not authenticated"
    }
    ```

### Send Email Verification

- **URL**: `/api/auth/verify-email`

- **Method**: `POST`

- **Description**: Sends a verification email to the current user's email address (mock implementation)

- **Authentication Required**: Yes

- **Success Response**:

  - **Code**: 200

  - **Content**:

    ```json
    {
      "success": true,
      "message": "Verification email sent (mock)",
      "_devInfo": {
        "token": "string",
        "verificationUrl": "string"
      }
    }
    ```

### Verify Email

- **URL**: `/api/auth/verify-email`
- **Method**: `GET`
- **Description**: Verifies a user's email address using a token
- **Query Parameters**:
  - `username`: The username of the user to verify
  - `token`: The verification token
- **Success Response**:
  - **Code**: 200
  - **Content**: HTML page confirming verification

## Users

### Register User

- **URL**: `/api/users/register`

- **Method**: `POST`

- **Description**: Creates a new user account

- **Request Body**:

  ```json
  {
    "username": "string",
    "displayName": "string",
    "password": "string",
    "email": "string"
  }
  ```

- **Success Response**:

  - **Code**: 201

  - **Content**:

    ```json
    {
      "id": "string",
      "username": "string",
      "displayName": "string",
      "email": "string",
      "emailVerified": false,
      "bio": "string",
      "trackCount": 0,
      "followerCount": 0,
      "followingCount": 0,
      "theme": {
        "primaryColor": "string",
        "backgroundColor": "string",
        "textColor": "string"
      },
      "createdAt": "string",
      "updatedAt": "string",
      "plan": "string",
      "trackLimit": number,
      "trackIds": []
    }
    ```

- **Error Response**:

  - **Code**: 409

  - **Content**:

    ```json
    {
      "error": "Username already taken",
      "message": "The username \"example\" is already in use"
    }
    ```

### Get User Profile

- **URL**: `/api/users/:username/profile`

- **Method**: `GET`

- **Description**: Gets a user's profile information

- **Success Response**:

  - **Code**: 200

  - **Content**:

    ```json
    {
      "id": "string",
      "username": "string",
      "displayName": "string",
      "email": "string",
      "emailVerified": boolean,
      "bio": "string",
      "profileImage": "string",
      "website": "string",
      "socialLinks": {
        "twitter": "string",
        "instagram": "string",
        "soundcloud": "string"
      },
      "followerCount": number,
      "followingCount": number,
      "trackCount": number,
      "theme": {
        "primaryColor": "string",
        "backgroundColor": "string",
        "textColor": "string",
        "fontFamily": "string"
      },
      "createdAt": "string",
      "updatedAt": "string",
      "lastLoginAt": "string",
      "plan": "string",
      "trackLimit": number,
      "trackIds": ["string"]
    }
    ```

### Update User Profile

- **URL**: `/api/users/:username/profile`

- **Method**: `PATCH`

- **Description**: Updates a user's profile information

- **Authentication Required**: Yes (must be the profile owner)

- **Request Body**:

  ```json
  {
    "displayName": "string",
    "bio": "string",
    "website": "string",
    "socialLinks": {
      "twitter": "string",
      "instagram": "string",
      "soundcloud": "string"
    },
    "theme": {
      "primaryColor": "string",
      "backgroundColor": "string",
      "textColor": "string",
      "fontFamily": "string"
    }
  }
  ```

- **Success Response**:

  - **Code**: 200

  - **Content**:

    ```json
    {
      "success": true,
      "message": "Profile updated successfully",
      "user": {
        "id": "string",
        "username": "string",
        "displayName": "string",
        "email": "string",
        "emailVerified": boolean,
        "bio": "string",
        "profileImage": "string",
        "website": "string",
        "socialLinks": {
          "twitter": "string",
          "instagram": "string",
          "soundcloud": "string"
        },
        "followerCount": number,
        "followingCount": number,
        "trackCount": number,
        "theme": {
          "primaryColor": "string",
          "backgroundColor": "string",
          "textColor": "string",
          "fontFamily": "string"
        },
        "createdAt": "string",
        "updatedAt": "string",
        "lastLoginAt": "string",
        "plan": "string",
        "trackLimit": number,
        "trackIds": ["string"]
      }
    }
    ```

### Get User Tracks

- **URL**: `/api/users/:username/tracks`

- **Method**: `GET`

- **Description**: Gets a list of tracks uploaded by a user

- **Success Response**:

  - **Code**: 200

  - **Content**:

    ```json
    [
      {
        "id": "string",
        "userId": "string",
        "username": "string",
        "title": "string",
        "filename": "string",
        "url": "string",
        "loopStart": number,
        "loopEnd": number,
        "duration": number,
        "uploadedAt": "string",
        "createdAt": "string",
        "updatedAt": "string"
      }
    ]
    ```

## Tracks

### Upload Track

- **URL**: `/api/upload`

- **Method**: `POST`

- **Description**: Uploads a new audio track

- **Authentication Required**: Yes

- **Request Body**: FormData with `audio` file and optional `title` field

- **Success Response**:

  - **Code**: 200

  - **Content**:

    ```json
    {
      "id": "string",
      "userId": "string",
      "username": "string",
      "title": "string",
      "filename": "string",
      "url": "string",
      "loopStart": number,
      "loopEnd": number,
      "duration": number,
      "uploadedAt": "string",
      "createdAt": "string",
      "updatedAt": "string"
    }
    ```

### Get Track

- **URL**: `/api/tracks/:id`

- **Method**: `GET`

- **Description**: Gets a track by ID

- **Success Response**:

  - **Code**: 200

  - **Content**:

    ```json
    {
      "id": "string",
      "userId": "string",
      "username": "string",
      "title": "string",
      "filename": "string",
      "url": "string",
      "loopStart": number,
      "loopEnd": number,
      "duration": number,
      "uploadedAt": "string",
      "createdAt": "string",
      "updatedAt": "string"
    }
    ```

### Delete Track

- **URL**: `/api/tracks/:id`

- **Method**: `DELETE`

- **Description**: Deletes a track by ID

- **Authentication Required**: Yes (must be the track owner)

- **Success Response**:

  - **Code**: 200

  - **Content**:

    ```json
    {
      "success": true,
      "message": "Track deleted successfully"
    }
    ```

## All Tracks

### Get All Tracks

- **URL**: `/api/tracks.json`

- **Method**: `GET`

- **Description**: Gets a list of all tracks on the platform

- **Success Response**:

  - **Code**: 200

  - **Content**:

    ```json
    [
      {
        "id": "string",
        "userId": "string",
        "username": "string",
        "title": "string",
        "filename": "string",
        "url": "string",
        "loopStart": number,
        "loopEnd": number,
        "duration": number,
        "uploadedAt": "string",
        "createdAt": "string",
        "updatedAt": "string"
      }
    ]
    ```

## Error Responses

All API endpoints may return these error responses:

### Bad Request

- **Code**: 400

- **Content**:

  ```json
  {
    "error": "string",
    "message": "string"
  }
  ```

### Unauthorized

- **Code**: 401

- **Content**:

  ```json
  {
    "error": "Unauthorized",
    "message": "Authentication required"
  }
  ```

### Forbidden

- **Code**: 403

- **Content**:

  ```json
  {
    "error": "Forbidden",
    "message": "You do not have permission to access this resource"
  }
  ```

### Not Found

- **Code**: 404

- **Content**:

  ```json
  {
    "error": "Not found",
    "message": "The requested resource was not found"
  }
  ```

### Rate Limited

- **Code**: 429

- **Content**:

  ```json
  {
    "error": "Too Many Requests",
    "message": "Rate limit exceeded. Please try again after X seconds."
  }
  ```

### Server Error

- **Code**: 500

- **Content**:

  ```json
  {
    "error": "string",
    "message": "string"
  }
  ```