---
name: x-api
description: Fetch tweets, user profiles, user timelines, and search X/Twitter using the official API v2. Use when you need to get a specific tweet, look up a user's profile, fetch their recent posts, or search for tweets matching a query.
---

# X/Twitter API v2

Fetch tweets, profiles, and search using Bearer token authentication.

## Authentication

All requests require:
```
Authorization: Bearer $X_BEARER_TOKEN
```

Get your Bearer token at https://developer.x.com/en/portal/dashboard

## Get a Single Tweet

```bash
curl -s "https://api.x.com/2/tweets/TWEET_ID?tweet.fields=created_at,author_id,public_metrics,conversation_id&expansions=author_id&user.fields=username,name" \
  -H "Authorization: Bearer $X_BEARER_TOKEN"
```

Extract tweet ID from URL: `https://x.com/user/status/1234567890` → `1234567890`

**Example:**
```bash
curl -s "https://api.x.com/2/tweets/1234567890?tweet.fields=created_at,author_id,public_metrics&expansions=author_id&user.fields=username,name" \
  -H "Authorization: Bearer $X_BEARER_TOKEN"
```

## Get User Profile

**By username:**
```bash
curl -s "https://api.x.com/2/users/by/username/USERNAME?user.fields=description,public_metrics,created_at,location,url,profile_image_url" \
  -H "Authorization: Bearer $X_BEARER_TOKEN"
```

**By user ID:**
```bash
curl -s "https://api.x.com/2/users/USER_ID?user.fields=description,public_metrics,created_at,location,url,profile_image_url" \
  -H "Authorization: Bearer $X_BEARER_TOKEN"
```

## Get User's Tweets (Paginated)

```bash
curl -s "https://api.x.com/2/users/USER_ID/tweets?tweet.fields=created_at,public_metrics&max_results=10" \
  -H "Authorization: Bearer $X_BEARER_TOKEN"
```

**With pagination:**
```bash
# First page
curl -s "https://api.x.com/2/users/USER_ID/tweets?max_results=10" \
  -H "Authorization: Bearer $X_BEARER_TOKEN"

# Next page (use pagination_token from previous response)
curl -s "https://api.x.com/2/users/USER_ID/tweets?max_results=10&pagination_token=NEXT_TOKEN" \
  -H "Authorization: Bearer $X_BEARER_TOKEN"
```

**Parameters:**
- `max_results`: 5-100 (default 10)
- `pagination_token`: from `meta.next_token` in response
- `exclude`: `retweets,replies` to filter

## Search Recent Tweets

```bash
curl -s "https://api.x.com/2/tweets/search/recent?query=SEARCH_QUERY&tweet.fields=created_at,author_id,public_metrics&expansions=author_id&user.fields=username,name&max_results=10" \
  -H "Authorization: Bearer $X_BEARER_TOKEN"
```

**Query operators:**
- `from:username` — tweets from a user
- `to:username` — replies to a user
- `"exact phrase"` — exact match
- `keyword1 keyword2` — both words (AND)
- `keyword1 OR keyword2` — either word
- `-keyword` — exclude word
- `has:links` — tweets with links
- `has:media` — tweets with media
- `is:retweet` — only retweets
- `-is:retweet` — exclude retweets

**Example (search for AI tweets, no retweets):**
```bash
curl -s "https://api.x.com/2/tweets/search/recent?query=AI%20-is:retweet&max_results=10&tweet.fields=created_at,public_metrics&expansions=author_id&user.fields=username" \
  -H "Authorization: Bearer $X_BEARER_TOKEN"
```

## Get Thread (Conversation)

```bash
# Step 1: Get conversation_id from original tweet
curl -s "https://api.x.com/2/tweets/TWEET_ID?tweet.fields=conversation_id" \
  -H "Authorization: Bearer $X_BEARER_TOKEN"

# Step 2: Search for all tweets in conversation
curl -s "https://api.x.com/2/tweets/search/recent?query=conversation_id:CONVERSATION_ID&tweet.fields=created_at,author_id&expansions=author_id&user.fields=username&max_results=100" \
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
    "id": "1234567890",
    "text": "Hello world",
    "author_id": "9876543210",
    "created_at": "2026-02-03T12:00:00.000Z",
    "public_metrics": {
      "retweet_count": 5,
      "reply_count": 2,
      "like_count": 42,
      "quote_count": 1
    }
  },
  "includes": {
    "users": [{"id": "9876543210", "username": "example", "name": "Example User"}]
  }
}
```

**Paginated response includes:**
```json
{
  "meta": {
    "result_count": 10,
    "next_token": "abc123",
    "previous_token": "xyz789"
  }
}
```

## Rate Limits

- Tweet lookup: 300 requests / 15 min
- User lookup: 300 requests / 15 min
- User tweets: 1500 requests / 15 min
- Search: 180 requests / 15 min (recent), 300 / 15 min (full archive with Pro)

## Tips

- Always include `expansions=author_id` and `user.fields=username,name` to get usernames
- URL-encode query parameters with spaces or special characters
- For threads, sort results by `created_at` for chronological order
- Use `-is:retweet` in search to get original tweets only
- The `public_metrics` field gives you likes, retweets, replies, quotes
