---
name: gdrive
description: Lists, downloads, uploads and shares Google Drive files through the Drive API v3 with curl. Use when the user wants to work with files or folders in Google Drive.
---

# Google Drive files

## Authentication

You need an OAuth access token in `GOOGLE_DRIVE_TOKEN`. Ways to get one:

- With the gcloud CLI and a user account: `gcloud auth print-access-token`
- With a service account key: `gcloud auth activate-service-account --key-file="$GOOGLE_SERVICE_ACCOUNT_JSON" && gcloud auth print-access-token`

Never print the token or the key file in the chat.

## Operations

List files in a folder:
```bash
curl -s -H "Authorization: Bearer $GOOGLE_DRIVE_TOKEN" \
  "https://www.googleapis.com/drive/v3/files?q='<FOLDER_ID>'+in+parents&fields=files(id,name,mimeType,size)"
```

Download a file:
```bash
curl -L -H "Authorization: Bearer $GOOGLE_DRIVE_TOKEN" \
  "https://www.googleapis.com/drive/v3/files/<FILE_ID>?alt=media" -o output_file
```

Download a public file without a token (small files; for large public files use `pip install gdown` and `gdown <FILE_ID>`):
```bash
curl -L "https://drive.google.com/uc?export=download&id=<FILE_ID>" -o output_file
```

Upload a file (multipart):
```bash
curl -X POST -H "Authorization: Bearer $GOOGLE_DRIVE_TOKEN" \
  -F "metadata={\"name\":\"filename.mp4\",\"parents\":[\"<FOLDER_ID>\"]};type=application/json;charset=UTF-8" \
  -F "file=@/path/to/file.mp4;type=video/mp4" \
  "https://www.googleapis.com/upload/drive/v3/files?uploadType=multipart"
```

Share with anyone who has the link — only when the user asks, and say that anyone with the link will be able to open it:
```bash
curl -X POST -H "Authorization: Bearer $GOOGLE_DRIVE_TOKEN" -H "Content-Type: application/json" \
  -d '{"role":"reader","type":"anyone"}' \
  "https://www.googleapis.com/drive/v3/files/<FILE_ID>/permissions"
```

## Steps

1. Lists: show a readable table of names and IDs.
2. Downloads: save to `/tmp` or the current folder unless the user names one.
3. Always show file names and IDs in the result.
