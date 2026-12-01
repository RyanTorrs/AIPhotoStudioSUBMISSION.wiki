# Firestore Database Report

## Part 1: Database Setup and Stored Data Structure

The application uses **Firebase Cloud Firestore** as its Google database. It does not use Google Datastore. Firestore is a NoSQL document database that integrates with Firebase Authentication and supports user-specific documents, filtering, sorting, and pagination.

The Firebase project used by the application is:

```text
project-2-pinboard-2026
```

The backend connects to Firebase through the Firebase Admin SDK. The configuration is implemented in `src/config/firebase.js`.

### Firestore hierarchy

The main Firestore structure is:

```text
users/{userId}
    creations/{creationId}
    mediaUploadSessions/{uploadId}
    googlePhotosSessions/{sessionId}
    integrations/googlePhotos

googlePhotosOAuthStates/{stateId}
```

The application uses the authenticated Firebase user ID as `{userId}`. This keeps each user's data separated from other users' data.

### Why the Firebase and Cloud Storage links are different

The two console links point to two different Google services:

| Link | Service | What it contains |
| --- | --- | --- |
| `console.firebase.google.com/.../firestore/.../customers/...` | Cloud Firestore | A document containing structured fields such as a name, email, status, or other customer data. |
| `console.cloud.google.com/storage/.../users/.../creations/.../sourceImage` | Google Cloud Storage | The actual uploaded image file. |

The first link represents a Firestore document at approximately:

```text
customers/7wvHMitgHzl5Fz2QCgxd
```

The second link represents a Cloud Storage object at:

```text
users/1CoLANnORcTdeYOWGZcZMo1wPJF2/creations/Yi549nAO43fipcXC5ow1/sourceImage/{uploadId}
```

These are different because Firestore and Cloud Storage have different purposes:

- **Firestore** stores application data as collections and documents.
- **Cloud Storage** stores binary files such as images and audio.

For an uploaded image in the current Pinboard application, the relationship is:

```text
Firestore document:
users/{userId}/creations/{creationId}
    media.sourceImage.objectPath
        └── references the file in Cloud Storage

Cloud Storage object:
users/{userId}/creations/{creationId}/sourceImage/{uploadId}
```

Therefore, the `userId` and `creationId` in the Storage URL should match the user and creation document in Firestore. The random `uploadId` identifies a particular upload version.

#### Important note about the `customers` link

The `customers/{id}` Firestore URL is separate from the current image-creation structure. The current project documentation and frontend label the customer directory as an optional **MongoDB demo collection**, accessed through `/api/demo/customers`. The normal Pinboard image workflow uses Firestore paths under `users/{userId}/creations/{creationId}` and Cloud Storage for image files.

If a `customers` document exists in Firestore, it may be legacy data, data from an earlier version, or data created separately in the Firebase Console. It is not the same record as the uploaded image and it is not the document referenced by the Storage path.

The Customers page in the frontend is explicitly described as using the MongoDB `customers` collection. It should not be confused with the Firestore `users` and `creations` collections used by the main application.

### User documents

A user profile is stored at:

```text
users/{userId}
```

Example document:

```json
{
  "uid": "firebase-user-id",
  "email": "user@example.com",
  "displayName": "User Name",
  "photoURL": "",
  "credits": 0,
  "subscription": "free",
  "pinterest": {
    "connected": false
  },
  "createdAt": "Firestore timestamp",
  "updatedAt": "Firestore timestamp"
}
```

The profile is created or initialized when the app calls:

```http
GET /api/users/me
```

### Creation documents

Each saved image creation is stored as a subcollection of the authenticated user:

```text
users/{userId}/creations/{creationId}
```

Example creation document:

```json
{
  "userId": "firebase-user-id",
  "instructions": "Make the image black and white",
  "status": "draft",
  "metadata": {},
  "pinterest": {},
  "media": {
    "sourceImage": {
      "objectPath": "users/user-id/creations/creation-id/sourceImage/upload-id",
      "contentType": "image/png",
      "sizeBytes": 245678,
      "width": 1200,
      "height": 800,
      "updatedAt": "2026-11-30T20:00:00.000Z"
    }
  },
  "revisionCount": 0,
  "isDeleted": false,
  "createdAt": "Firestore timestamp",
  "updatedAt": "Firestore timestamp"
}
```

Supported creation statuses are:

```text
draft
processing
completed
failed
```

Images and audio files are not stored directly inside Firestore. They are stored in a private Google Cloud Storage bucket. Firestore stores the object path and metadata, including the content type, file size, image dimensions, and update time.

Temporary upload sessions are stored in:

```text
users/{userId}/mediaUploadSessions/{uploadId}
```

These documents contain the creation ID, media type, expected content type, expected file size, staging path, status, expiration time, and creation time.

Google Photos integration data is stored separately. OAuth tokens are encrypted before being stored at:

```text
users/{userId}/integrations/googlePhotos
```

Google Photos Picker sessions are stored at:

```text
users/{userId}/googlePhotosSessions/{sessionId}
```

The Firestore implementation is primarily in:

- `src/config/firebase.js`
- `src/services/firestoreService.js`
- `src/services/mediaStorageService.js`
- `src/services/googlePhotosService.js`

## Part 2: Adding, Updating, Removing, and Querying Data

All protected requests from the app include a Firebase ID token. The API verifies the token, obtains the user's Firebase UID, and uses that UID to access the correct Firestore documents.

### Adding a creation

When a user uploads an image, the app first creates a draft creation:

```http
POST /api/creations
Content-Type: application/json

{
  "status": "draft"
}
```

The server creates a new Firestore document with a generated `creationId` and fields such as `status`, `media`, `revisionCount`, `isDeleted`, `createdAt`, and `updatedAt`.

### Adding an image

The app then requests an upload session:

```http
POST /api/creations/{creationId}/media/sourceImage/uploads
Content-Type: application/json

{
  "contentType": "image/png",
  "sizeBytes": 245678
}
```

The API creates a temporary upload-session document and returns a short-lived signed Cloud Storage URL. The browser uploads the image directly to Cloud Storage. The app then completes the upload:

```http
POST /api/creations/{creationId}/media/uploads/{uploadId}/complete
```

The server validates the file, moves it from staging storage to its final location, and updates the Firestore creation document with `media.sourceImage` metadata.

Google Photos imports also create a draft creation and then store the selected image using the same media validation and storage process.

### Updating a creation

Creation fields can be updated with a `PATCH` request:

```http
PATCH /api/creations/{creationId}
Content-Type: application/json

{
  "instructions": "Apply a blue watermark",
  "status": "processing",
  "metadata": {
    "source": "manual-edit"
  }
}
```

The backend updates only the allowed fields and automatically updates the `updatedAt` timestamp.

The user profile can also be updated:

```http
PATCH /api/users/me
Content-Type: application/json

{
  "displayName": "Updated Name",
  "photoURL": "https://example.com/photo.jpg"
}
```

When an existing image is replaced, the new image metadata is written to the creation's `media` map and the previous Cloud Storage object is deleted.

### Removing a creation

The app removes a creation with:

```http
DELETE /api/creations/{creationId}
```

The server performs the following cleanup:

1. Deletes the creation's media files from Cloud Storage.
2. Deletes related media upload sessions.
3. Deletes related Google Photos Picker sessions.
4. Marks the Firestore creation document as deleted.

The creation uses a soft-delete flag rather than being immediately removed from Firestore:

```json
{
  "isDeleted": true,
  "deletedAt": "Firestore timestamp",
  "updatedAt": "Firestore timestamp"
}
```

Deleted creations are excluded from normal reads and lists.

### Queries performed by the application

#### List creations

The Account page requests the user's creations with:

```http
GET /api/creations?limit=12
```

The backend performs the equivalent Firestore query:

```javascript
firestore
  .collection("users")
  .doc(userId)
  .collection("creations")
  .where("isDeleted", "==", false)
  .orderBy("createdAt", "desc")
  .limit(limit + 1);
```

One extra document is retrieved so the API can determine whether another page exists. The response includes a `nextCursor` when more records are available.

#### Filter by status

```http
GET /api/creations?status=completed
```

This adds the following Firestore filter:

```javascript
.where("status", "==", "completed")
```

#### Search creations

```http
GET /api/creations?search=watermark
```

The API searches the returned creation data for the search terms. It checks values such as the creation ID, instructions, status, media URLs, and metadata.

#### Filter by date

```http
GET /api/creations?from=2026-01-01&to=2026-12-31
```

The API filters creations using their `createdAt` timestamps.

#### Pagination

```http
GET /api/creations?limit=12&cursor={creationId}
```

For an unfiltered request, the backend uses the previous creation document as the starting point:

```javascript
.startAfter(cursorSnapshot)
```

#### Retrieve one creation

```http
GET /api/creations/{creationId}
```

The API reads the document at:

```text
users/{userId}/creations/{creationId}
```

If the document does not exist or has `isDeleted: true`, the API returns a not-found response.

#### Retrieve an uploaded image

```http
GET /api/creations/{creationId}/media/sourceImage/download-url
```

This request reads the image metadata from Firestore and returns a short-lived signed Cloud Storage URL. The image itself is not returned from Firestore.

### Checking uploaded images

Uploaded images can be checked in the app's Account page, where each creation requests a temporary download URL. They can also be inspected in the Firebase Console:

```text
Firebase Console → Storage → Files
```

The storage path is usually:

```text
users/{userId}/creations/{creationId}/sourceImage/{uploadId}
```

The corresponding Firestore document can be found at:

```text
Firestore Database → users → {userId} → creations → {creationId}
```

The `media.sourceImage.objectPath` field confirms the relationship between the Firestore record and the stored image.

