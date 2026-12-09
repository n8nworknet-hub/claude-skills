---
name: tiktok
description: Posts a video to TikTok through the Content Posting API (direct post), or prepares a caption and hashtags for a manual upload when the API is not set up. Use when the user wants to publish or upload a video to TikTok.
---

# Post to TikTok

## What the API needs

- A TikTok developer app with the Content Posting API and the `video.publish` scope.
- A user access token in `TIKTOK_ACCESS_TOKEN` (from TikTok's OAuth flow). Never print it.
- Until TikTok audits the app, everything it posts is visible only to the account owner (private). Tell the user this before the first post.
- Post only with the user's explicit consent, and only with the privacy level they chose.

## Steps

1. **Ask TikTok what this account allows.** Show the user `privacy_level_options`, and check the video is not longer than `max_video_post_duration_sec`:
   ```bash
   curl -s -X POST "https://open.tiktokapis.com/v2/post/publish/creator_info/query/" \
     -H "Authorization: Bearer $TIKTOK_ACCESS_TOKEN" \
     -H "Content-Type: application/json; charset=UTF-8"
   ```
2. **Start the post.** `privacy_level` must be one of the `privacy_level_options` from step 1. The caption (`title`) can be up to 2200 characters, hashtags included. `brand_content_toggle` is required: `true` only for a paid partnership.
   ```bash
   curl -s -X POST "https://open.tiktokapis.com/v2/post/publish/video/init/" \
     -H "Authorization: Bearer $TIKTOK_ACCESS_TOKEN" \
     -H "Content-Type: application/json; charset=UTF-8" \
     -d '{
       "post_info": {
         "title": "<caption with #hashtags>",
         "privacy_level": "<one of privacy_level_options>",
         "disable_duet": false,
         "disable_comment": false,
         "disable_stitch": false,
         "video_cover_timestamp_ms": 1000,
         "brand_content_toggle": false
       },
       "source_info": {
         "source": "FILE_UPLOAD",
         "video_size": <file size in bytes>,
         "chunk_size": <file size in bytes>,
         "total_chunk_count": 1
       }
     }'
   ```
   The response has `publish_id` and `upload_url`. The upload URL is valid for one hour. Each access token may call this endpoint 6 times a minute.
3. **Upload the file** to `upload_url` (use the whole URL, query string included):
   ```bash
   SIZE=$(wc -c < video.mp4 | tr -d ' ')
   curl -s -X PUT "<upload_url>" \
     -H "Content-Type: video/mp4" \
     -H "Content-Length: $SIZE" \
     -H "Content-Range: bytes 0-$((SIZE-1))/$SIZE" \
     --data-binary @video.mp4
   ```
   Supported types: `video/mp4`, `video/quicktime`, `video/webm`.
4. Report the `publish_id` and any `error.code` other than `ok`.

`PULL_FROM_URL` instead of `FILE_UPLOAD` lets TikTok fetch the video from a URL, but only from a domain or URL prefix the developer has verified.

## Without the API

1. Get the video file (for example with the `gdrive` or `yt-download` skills).
2. Write a caption and 3–5 relevant hashtags for the user to paste.
3. The user uploads it in the TikTok app; vertical 1080×1920 MP4 works best.
