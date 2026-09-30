Updated Firebase Console → homebase-8920a project → Firestore Database → Rules

rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {

    // =========================
    // USERS
    // =========================
    match /users/{userId} {
      allow read, write: if request.auth != null
        && request.auth.uid == userId;
    }


    // =========================
    // HOUSES
    // =========================
    match /houses/{houseId} {

      // House document
      allow read, write: if request.auth != null;


      // =========================
      // HOUSE MEMBERS
      // =========================
      match /members/{memberId} {
        allow read, write: if request.auth != null;
      }


      // =========================
      // NOTES
      // =========================
      match /notes/{noteId} {
        allow read, write: if request.auth != null;
      }


      // =========================
      // GROCERIES
      // =========================
      match /groceries/{groceryId} {
        allow read, write: if request.auth != null;
      }


      // =========================
      // CHAT MESSAGES
      // =========================
      match /messages/{messageId} {
        allow read, write: if request.auth != null;
      }


      // =========================
      // CALENDAR EVENTS
      // =========================
      match /events/{eventId} {
        allow read, write: if request.auth != null;
      }
    }
  }
}
