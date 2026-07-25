---
title : "Authentication and API Integration"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.10.2 </b> "
---

Connect the React application to the authenticated HTTP API, then upload files directly to Amazon S3 using Presigned URLs returned by the backend.

## Create an authenticated API client

Create a shared Axios client in `src/lib/apiClient.ts`:

```ts
import axios, {
  AxiosError,
  type InternalAxiosRequestConfig,
} from "axios";
import { authService } from "../services/authService";

interface RetryableRequest extends InternalAxiosRequestConfig {
  _authRetry?: boolean;
}

export const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  headers: {
    "Content-Type": "application/json",
  },
  timeout: 30_000,
});

apiClient.interceptors.request.use((config) => {
  const accessToken = authService.getToken();

  if (accessToken) {
    config.headers.Authorization = `Bearer ${accessToken}`;
  }

  return config;
});

apiClient.interceptors.response.use(
  (response) => response,
  async (error: AxiosError) => {
    const request = error.config as RetryableRequest | undefined;

    if (
      error.response?.status === 401 &&
      request &&
      !request._authRetry &&
      authService.hasRefreshToken()
    ) {
      request._authRetry = true;

      try {
        const accessToken = await authService.refreshAccessToken();
        request.headers.Authorization = `Bearer ${accessToken}`;
        return apiClient(request);
      } catch {
        authService.clearSession();
        window.location.assign("/login?reason=session_expired");
      }
    }

    return Promise.reject(error);
  },
);
```

![Api client](/images/5-Workshop/5.10/5.10.2/5.10.2.1.png)

## Request flow and automatic token refresh

The access token and refresh token are managed by `authService` in `sessionStorage` using the following keys:

```text
cognito_access_token
cognito_refresh_token
```

A refresh token is issued only when the Cognito App Client supports the Authorization Code flow and the initial sign-in returns a refresh token. The application does not print tokens to the console or send the refresh token to Amazon API Gateway.

```mermaid
flowchart LR
    UI["React page"] --> CLIENT["Axios API client"]
    CLIENT -->|"Bearer access token"| API["API Gateway"]
    API -->|"2xx"| UI
    API -->|"401"| REFRESH["Cognito /oauth2/token"]
    REFRESH -->|"New access token"| RETRY["Retry once"]
    RETRY --> API
    REFRESH -->|"Refresh failed"| LOGIN["Clear session and redirect to /login"]
```

The interceptor treats only HTTP `401` responses as expired-session events. CORS errors, network failures, `403`, `404`, or server errors are not mistakenly treated as expired access tokens.

## Implement document APIs

The application uses the following document endpoints:

| Function | Method | Endpoint |
|---|---:|---|
| List documents | `GET` | `/documents` |
| Get document details | `GET` | `/documents/{documentId}` |
| Get scan result | `GET` | `/documents/{documentId}/scan-result` |
| Request upload URL | `POST` | `/upload-url` |
| Request download URL | `GET` | `/documents/{documentId}/download-url` |
| Delete document | `DELETE` | `/documents/{documentId}` |

Example service for listing documents and retrieving document details:

```ts
import { apiClient } from "../lib/apiClient";

export async function getDocuments(limit = 20) {
  const response = await apiClient.get("/documents", {
    params: { limit },
  });

  return response.data;
}

export async function getDocument(documentId: string) {
  const response = await apiClient.get(
    `/documents/${encodeURIComponent(documentId)}`,
  );

  return response.data;
}
```

## Upload files using a Presigned URL

The upload process consists of two requests:

1. Send file metadata to the backend to obtain a Presigned URL.
2. Upload the file directly to Amazon S3 using an HTTP `PUT` request.

```ts
import axios from "axios";
import { apiClient } from "../lib/apiClient";

interface UploadUrlRequest {
  fileName: string;
  contentType: string;
  fileSize: number;
}

interface UploadUrlResponse {
  documentId: string;
  uploadUrl: string;
  s3Key?: string;
  expiresIn?: number;
}

export async function requestUploadUrl(file: File) {
  const payload: UploadUrlRequest = {
    fileName: file.name,
    contentType: file.type || "application/octet-stream",
    fileSize: file.size,
  };

  const response = await apiClient.post<UploadUrlResponse>(
    "/upload-url",
    payload,
  );

  return response.data;
}

export async function uploadFileToS3(
  uploadUrl: string,
  file: File,
  onProgress?: (percent: number) => void,
) {
  await axios.put(uploadUrl, file, {
    headers: {
      "Content-Type": file.type || "application/octet-stream",
    },
    timeout: 10 * 60 * 1000,
    onUploadProgress: ({ loaded, total }) => {
      if (total) {
        onProgress?.(Math.round((loaded / total) * 100));
      }
    },
  });
}
```

{{% notice warning %}}
The `PUT` request to the Amazon S3 Presigned URL must not use `apiClient` and must not include the Cognito access token. The `Content-Type` header must exactly match the content type specified when requesting the Presigned URL.
{{% /notice %}}

The frontend continuously polls the document processing status until one of the following states is returned:

```text
SAFE
REJECTED
MANUAL_REVIEW
MALWARE_SCAN_ERROR
AI_ERROR
DECISION_ERROR
DELETED
```

Polling also stops when the component is unmounted, the browser goes offline, or the configured timeout expires. The **Refresh Status** button allows the user to manually retry without creating another upload request.

## Download and delete documents

Display the **Download** button only when the document status is `SAFE`, the final decision is `ALLOW`, and the backend returns `downloadAvailable: true`.

```ts
export async function getDownloadUrl(documentId: string) {
  const response = await apiClient.get(
    `/documents/${encodeURIComponent(documentId)}/download-url`,
  );

  return response.data;
}

export async function deleteDocument(documentId: string) {
  const response = await apiClient.delete(
    `/documents/${encodeURIComponent(documentId)}`,
  );

  return response.data;
}
```

Presigned download URLs have a short lifetime. The frontend requests the URL only when the user clicks **Download**, then immediately opens the returned URL. Do not store Presigned URLs in local storage or write them to the browser console.

## Integrate the administration pages

User administration endpoints:

| Function | Method | Endpoint |
|---|---:|---|
| List users | `GET` | `/admin/users` |
| Get user details | `GET` | `/admin/users/{username}` |
| Enable user | `POST` | `/admin/users/{username}/enable` |
| Disable user | `POST` | `/admin/users/{username}/disable` |

Document administration endpoints:

| Function | Method | Endpoint |
|---|---:|---|
| List all documents | `GET` | `/admin/documents?status=all&limit=100` |
| Get review information and history | `GET` | `/admin/documents/{documentId}/review` |
| Get preview URL | `GET` | `/admin/documents/{documentId}/preview-url` |
| Submit review decision | `POST` | `/admin/documents/{documentId}/review` |

Do not call `GET /admin/documents/{documentId}` because the backend does not provide this route. The review details page must retrieve data from the `/review` endpoint, while the document preview must be requested separately through `/preview-url`.

The review payload uses `decision` and `reason`:

```ts
type ReviewDecision = "APPROVE" | "REJECT";

interface ReviewRequest {
  decision: ReviewDecision;
  reason: string;
}

export async function submitReview(
  documentId: string,
  payload: ReviewRequest,
) {
  if (payload.reason.trim().length < 10) {
    throw new Error("The review reason must contain at least 10 characters.");
  }

  const response = await apiClient.post(
    `/admin/documents/${encodeURIComponent(documentId)}/review`,
    {
      decision: payload.decision,
      reason: payload.reason.trim(),
    },
  );

  return response.data;
}
```

Handle errors consistently:

- `401`: End the current session and redirect the user to sign in again.
- `403`: Display **Access Denied** without exposing the Admin interface.
- `404`: Display **Document not found** without revealing resource ownership.
- `409`: Reload the document because its processing or review status has changed.
- `429`: Retry using limited exponential backoff.
- `5xx`: Display a generic error message together with the request ID if provided by the API.

## Verify CORS and the complete workflow

The HTTP API must allow the frontend origin together with the `Authorization` and `Content-Type` headers. The quarantine bucket CORS configuration created in Section 5.3 must allow the `PUT` method.

Test user sign-in, document pagination, uploads, status polling, downloads, deletions, administrator reviews, and user management. Verify that AWS credentials, access tokens, Presigned URLs, and untrusted extracted document content never appear in logs or browser storage created by your application.