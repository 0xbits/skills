---
name: x-api
description: Fetch tweets, user profiles, timelines, and search X/Twitter using the official API v2. Use when you need to get a specific tweet by ID, look up a user's profile by username, fetch a user's recent posts, search for tweets matching a query, or retrieve conversation threads. Handles pagination for large result sets.
license: MIT
metadata:
  author: 0xbits
  version: "1.0"
---

# X/Twitter API v2

Fetch tweets, profiles, and search using Bearer token authentication.

## Authentication

Set `X_BEARER_TOKEN` environment variable. Get one at https://developer.x.com/en/portal/dashboard

All requests include header: `-H "Authorization: Bearer $X_BEARER_TOKEN"`

## Get Tweet by ID

Extract ID from URL `https://x.com/user/status/1234567890` → `1234567890`

```bash
curl -s "https://api.x.com/2/tweets/TWEET_ID?tweet.fields=created_at,author_id,public_metrics,conversation_id&expansions=author_id&user.fields=username,name" \
  -H "Authorization: Bearer $X_BEARER_TOKEN"
```

## Get User Profile

**By username:**
```bash
curl -s "https://api.x.com/2/users/by/username/USERNAME?user.fields=description,public_metrics,created_at,location,url,profile_image_url" \
  -H "Authorization: Bearer $X_BEARER_TOKEN"
```

**By ID:**
```bash
curl -s "https://api.x.com/2/users/USER_ID?user.fields=description,public_metrics,created_at,location,url,profile_image_url" \
  -H "Authorization: Bearer $X_BEARER_TOKEN"
```

## Get User's Tweets

Requires user ID (get from profile lookup first).

```bash
curl -s "https://api.x.com/2/users/USER_ID/tweets?tweet.fields=created_at,public_metrics&max_results=10" \
  -H "Authorization: Bearer $X_BEARER_TOKEN"
```

**Pagination:** Use `pagination_token` from `meta.next_token`:
```bash
curl -s "https://api.x.com/2/users/USER_ID/tweets?max_results=10&pagination_token=NEXT_TOKEN" \
  -H "Authorization: Bearer $X_BEARER_TOKEN"
```

**Filter retweets/replies:** Add `&exclude=retweets,replies`

## Search Recent Tweets

```bash
curl -s "https://api.x.com/2/tweets/search/recent?query=QUERY&tweet.fields=created_at,author_id,public_metrics&expansions=author_id&user.fields=username&max_results=10" \
  -H "Authorization: Bearer $X_BEARER_TOKEN"
```

**Query operators:**
- `from:username` — from user
- `to:username` — replies to user
- `"exact phrase"` — exact match
- `word1 word2` — AND (both words)
- `word1 OR word2` — either word
- `-word` — exclude
- `has:links` / `has:media` — filter by content
- `-is:retweet` — exclude retweets

**Example (AI tweets, no retweets):**
```bash
curl -s "https://api.x.com/2/tweets/search/recent?query=AI%20-is:retweet&max_results=10&tweet.fields=created_at,public_metrics&expansions=author_id&user.fields=username" \
  -H "Authorization: Bearer $X_BEARER_TOKEN"
```

## Get Thread/Conversation

```bash
# Get conversation_id from tweet
curl -s "https://api.x.com/2/tweets/TWEET_ID?tweet.fields=conversation_id" \
  -H "Authorization: Bearer $X_BEARER_TOKEN"

# Fetch all tweets in conversation
curl -s "https://api.x.com/2/tweets/search/recent?query=conversation_id:CONV_ID&tweet.fields=created_at,author_id&expansions=author_id&user.fields=username&max_results=100" \
  -H "Authorization: Bearer $X_BEARER_TOKEN"
```

## Common Fields

**tweet.fields:** `created_at`, `author_id`, `conversation_id`, `public_metrics`, `referenced_tweets`, `entities`, `attachments`

**user.fields:** `username`, `name`, `description`, `public_metrics`, `created_at`, `location`, `url`, `profile_image_url`, `verified`

**expansions:** `author_id`, `referenced_tweets.id`, `attachments.media_keys`

## Response Format

```json
{
  "data": {
    "id": "123",
    "text": "Hello",
    "author_id": "456",
    "public_metrics": {"retweet_count": 5, "like_count": 42}
  },
  "includes": {"users": [{"id": "456", "username": "example"}]},
  "meta": {"next_token": "abc123"}
}
```

## Rate Limits

| Endpoint | Limit (per 15 min) |
|----------|-------------------|
| Tweet lookup | 300 |
| User lookup | 300 |
| User tweets | 1500 |
| Search recent | 180 |

## Tips

- Always include `expansions=author_id&user.fields=username` to get usernames with tweets
- URL-encode queries with spaces: `AI%20agents`
- Use `public_metrics` for likes, retweets, replies
- Sort conversation results by `created_at` for chronological order
