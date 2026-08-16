# Together 💖 - Vibe Coding Technical Blueprint

This document contains the complete technical specification for **Together** (also known as CineSync), a real-time, browser-based "Watch Together" application.

## 1. Core Identity & Branding
- **Purpose**: A social platform for synchronized movie watching with real-time chat, GIF reactions, and AI-powered suggestions.
- **Design Aesthetic**: "Dark Mode First" with a dreamy, cloud-like atmosphere. Uses Vanta.js (Clouds) for the landing page background.
- **Tone**: Romantic and collaborative ("BFM" - Built for Manoshi).

## 2. Tech Stack
- **Framework**: Next.js 15 (App Router).
- **Frontend**: React 18, Tailwind CSS, Shadcn UI, Framer Motion (for animations).
- **Backend/Database**: Firebase Client SDK (Realtime Database & Storage).
- **AI**: Genkit with Google Gemini 2.5 Flash for content suggestions.
- **Icons**: Lucide React.
- **Animations**: Lottie (DotLottie) for loading states.

## 3. Database Schema (Firebase Realtime Database)
The application uses a flattened structure optimized for real-time listeners.

### `/users`
Stores global user profiles created during the first login.
```json
{
  "user_uuid": {
    "id": "string",
    "name": "string",
    "email": "string",
    "avatar": "base64_data_uri_or_picsum_url"
  }
}
```

### `/rooms`
The heart of the application.
```json
{
  "room_id": {
    "video": {
      "videoUrl": "string (Temporary Firebase Storage URL or Direct URL)",
      "fileName": "string",
      "hostId": "string",
      "isPlaying": "boolean",
      "progress": "number (seconds)",
      "expiresAt": "timestamp",
      "updatedAt": "serverTimestamp"
    },
    "chat": {
      "message_id": {
        "user": { "id": "string", "name": "string", "avatar": "string" },
        "text": "string (optional)",
        "gif": "string (optional)",
        "type": "text | gif",
        "timestamp": "serverTimestamp"
      }
    },
    "users": {
      "user_id": {
        "id": "string",
        "name": "string",
        "avatar": "string",
        "online": "boolean",
        "last_seen": "serverTimestamp"
      }
    }
  }
}
```

## 4. Key Logic & Synchronization Algorithms

### A. The "Instant Host Preview" Strategy
To eliminate the delay caused by uploading large video files:
1. **Selection**: Host selects a file via `<input type="file">`.
2. **Local Preview**: The host's `VideoPlayer` instantly loads the file using `URL.createObjectURL(file)`.
3. **Background Upload**: The `TempUploader` starts a `uploadBytesResumable` task to Firebase Storage (`/temp_videos/{roomId}/{timestamp}.mp4`).
4. **Broadcast**: Once the cloud URL is generated, the host updates `/rooms/{roomId}/video`.
5. **Viewer Join**: Viewers see a "Syncing" overlay until the cloud URL is available, at which point their player switches to the cloud stream.

### B. Real-time Playback Synchronization
- **State Source**: The `/rooms/{roomId}/video` node.
- **Listeners**: All users listen to this node via `onValue`.
- **Logic**:
  - If `data.isPlaying` differs from the local video state, call `.play()` or `.pause()`.
  - **Drift Correction**: If `Math.abs(data.progress - video.currentTime) > 2` seconds, perform a hard seek (`video.currentTime = data.progress`).
- **Throttling**: The host updates the database every 3 seconds during playback to keep everyone aligned without hitting rate limits.

### C. The Admin Panel
- **Security**: Basic client-side gatekeeping using a PIN (`0412`) and email check, stored in `localStorage` as a session token.
- **Functionality**: Aggregates all unique users from the global `/users` list and active `/rooms`. Allows destructive deletion of rooms and users across the entire RTDB.

## 5. Third-Party API Matrix

| API | Purpose | Endpoint Usage |
| --- | --- | --- |
| **TMDb** | Movie Search | Search by title to get posters and IDs for subtitles. |
| **Tenor** | GIF Integration | Search and featured GIFs for the chat room. |
| **OpenSubtitles** | Subtitles | Find `.srt` files by TMDb ID. Uses a Next.js API route proxy to handle auth and download. |
| **Google Gemini** | AI Suggestions | Genkit flow `suggestContent` takes a user mood description and returns a list of titles. |

## 6. Storage Strategy
- **Bucket Path**: `temp_videos/{roomId}/{filename}`.
- **MIME Type**: `video/*`.
- **CORS**: Must be configured in Google Cloud Console to allow the application domain to read/stream.
- **Lifecycle**: Recommended GCS Lifecycle Rule: `Delete object if age > 1 day` to optimize costs.

## 7. Environment Variables (.env)
- `NEXT_PUBLIC_ADMIN_EMAIL`: Admin access email.
- `NEXT_PUBLIC_ADMIN_PIN`: 4-digit numeric string.
- `TMDB_API_KEY`: Read Access Token (v4).
- `GEMINI_API_KEY`: Google AI SDK key.
- `TENOR_API_KEY`: Tenor API v2 key.
- `OPENSUBTITLES_API_KEY`: API Key from OpenSubtitles.com.

## 8. Development Commands
- `npm run dev`: Start the Next.js server.
- `npm run genkit:dev`: Start the Genkit UI for prompt testing.

---
*Created for Together 💖. Keep the vibe alive.*
