# n8n Video Content Workflow

Automated Hindi video content pipeline that fetches banking/cyber fraud news, generates AI-powered content, produces videos, requires manual approval, and publishes to WordPress & YouTube.

## Workflow Overview

```
Manual Trigger → Fetch Google News RSS → Parse RSS Items → Filter Relevant News
                                                              ↓
                                                       Dedup Check & Save
                                                              ↓
                                                        Check New Topic
                                                              ↓
                                                        Build Sarvam Prompt
                                                              ↓
                                                         Call Sarvam AI
                                                              ↓
                                                         Edit Fields
                                                              ↓
                                                        Call Sarvam Meta
                                                              ↓
                                                    Parse Sarvam Response
                                                              ↓
                                                     Prepare Video Paths
                                                              ↓
                                                   Generate Main Video ────────────────────┐
                                                              ↓                              ↓
                                                Generate Short Video    Upload Main to YouTube
                                                              ↓                              ↓
                                                     Verify Videos    Upload Short to YouTube
                                                              ↓                              ↓
                                                   Read Main Video Binary   Read Short Video For YouTube
                                                              ↓                              ↓
                                          Upload Main Video to Drive    Update DB — Published
                                                              ↓                              ↓
                                           Upload Short Video to Drive        Send Success Email
                                                              ↓
                                                         Collect Drive Links
                                                              ↓
                                                      Send Approval Email
                                                              ↓
                                                       Wait for Approval  ←── Pauses here, waiting for user response
                                                              ↓
                                                        Check Decision
                                                              ↓
                                                      ┌───── Approved? ─────┐
                                                      ↓                      ↓
                                              Publish to WordPress    Send Reject Email
                                                      ↓
                                                 HTTP Request
                                                      ↓
                                          Read Main Video For YouTube
                                                      ↓
                                             Upload Main to YouTube
                                                      ↓
                                          Read Short Video For YouTube
                                                      ↓
                                          Upload Short to YouTube
```

## Features

- **News Aggregation**: Fetches Hindi banking/cyber fraud news from Google News RSS
- **AI Content Generation**: Uses Sarvam AI to generate:
  - 700+ word spoken Hindi script as "Ram Krishan Dudeja" (retired SBI AGM)
  - Blog post HTML content
  - YouTube title and metadata
  - Shorts script
- **Video Generation**: Python-based video generator with Hindi text overlay
- **Cloud Storage**: Auto-uploads videos to Google Drive
- **Manual Approval**: Sends email with approve/reject links, waits for user response
- **Publishing**: Publishes approved content to WordPress and YouTube
- **Database Tracking**: Tracks all published topics in PostgreSQL

## Required Credentials

- **PostgreSQL**: Database for storing published topics
- **Gmail OAuth2**: For sending approval emails
- **Google Drive**: For video uploads
- **YouTube OAuth2**: For publishing videos
- **WordPress Basic Auth**: For publishing blog posts
- **Sarvam AI API**: For AI content generation

## Required Files

The workflow references local files that must exist on the n8n server:

- `/Users/ramdudeja/Desktop/Hindi-video-generator/` - Video generator directory
- `/Users/ramdudeja/Desktop/Hindi-video-generator/image_rk.png` - Background image for videos
- `/Users/ramdudeja/Desktop/Hindi-video-generator/generate_video.py` - Video generation script

## Installation

1. Import `workflow.json` into your n8n instance
2. Configure all required credentials in n8n
3. Update file paths in the following nodes to match your server:
   - `Prepare Video Paths`
   - `Generate Main Video`
   - `Generate Short Video`
4. Update email addresses in:
   - `Send Approval Email`
   - `Send Success Email`
   - `Send Reject Email`
5. Update URLs in:
   - `Publish to WordPress`
   - `HTTP Request`

## Usage

1. Open the workflow in n8n
2. Click "Execute Workflow" on the Manual Trigger node
3. Wait for the approval email
4. Click the approve/reject link in the email
5. If approved, content will be published to WordPress and YouTube

## Database Schema

```sql
CREATE TABLE published_topics (
    id SERIAL PRIMARY KEY,
    topic_title VARCHAR(500),
    topic_link VARCHAR(1000),
    fetched_at TIMESTAMP,
    wordpress_post_id VARCHAR(100),
    youtube_main_id VARCHAR(100),
    youtube_short_id VARCHAR(100),
    published_at TIMESTAMP
);
```

## License

MIT
