# Corners External API Reference

> **Platform**: [Corners](https://curate.corners.market/) — a curation and discovery platform.
> **Base URL**: `https://curate.corners.market/api/external`
> **Full Specification**: See [External API Reference](external-api-reference.md) for complete details.

Base URL: `https://curate.corners.market/api/external`
Auth: `x-api-key` header on every request. Rate limit: 100 req / 10 min.
Auth errors: 401 (missing/invalid key), 403 (API key does not have access to this user), 429 (rate limited).

**API Key Scoping**: Admin keys (ExternalApiKey) can access all users. User keys (UserApiKey) are scoped to their owner — they can only read data for and perform actions on behalf of the user who owns the key. Attempting to access another user's resources returns 403.

Pagination: All list endpoints accept `limit` + `offset` query params, return `{ total, limit, offset, hasMore }`.

## 1. Create User — `POST /users`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| username | string | Yes | Unique username |
| displayName | string | Yes | Display name |
| avatar | string | No | Avatar image URL |
| bio | string | No | User bio |

Response: `{ success, user: { id, username, displayName, avatar, bio, walletAddress, smartWalletAddress, createdAt } }`

| Status | Error |
|--------|-------|
| 400 | username and displayName are required |
| 409 | Username is already taken |

## 2. Get User Profile — `GET /users/{userId}`

User-scoped API keys can only access their own user's profile.

Response: `{ user: { id, username, displayName, avatar, bio, isVerified, walletAddress, smartWalletAddress, createdAt, followerCount, followingCount, cornerCount } }`

Errors: 403 API key ownership mismatch, 404 User not found.

## 3. Get User Wallet — `GET /users/{userId}/wallet`

User-scoped API keys can only access their own user's wallet.

Response:
```json
{
  "wallet": { "address": "string", "userId": "string" },
  "balances": {
    "USDC": { "address": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913", "balance": 0.0, "decimals": 6 },
    "WETH": { "address": "0x4200000000000000000000000000000000000006", "balance": 0.0, "decimals": 18 },
    "SAND": { "address": "0xac531Eb26Ca1d21b85126De8FB87E80E09002DcF", "balance": 0.0, "decimals": 18 }
  }
}
```

Errors: 403 API key ownership mismatch, 404 User/Wallet not found.

## 4. Get Followers — `GET /users/{userId}/followers`

Query: `limit` (default 50, max 100), `offset` (default 0).

Response: `{ followers: [{ id, username, displayName, avatar, isVerified, followedAt }], pagination }`

## 5. Get Following — `GET /users/{userId}/following`

Same params as Followers. Response key is `"following"` instead of `"followers"`.

## 6. Follow / Unfollow — `POST /users/{userId}/follow`

Toggle: first call follows, second unfollows.

| Field | In | Type | Required | Description |
|-------|----|------|----------|-------------|
| userId | path | string | Yes | Target user |
| followerId | body | string | Yes | Follower (external API user) |

Response: `{ success, action: "followed"|"unfollowed", following: bool }`

| Status | Error |
|--------|-------|
| 400 | followerId is required |
| 400 | Cannot follow yourself |
| 404 | User not found / Target user not found |

## 7. List Corners — `GET /corners`

Query: `limit` (default 20, max 100), `offset` (default 0).

Response: `{ corners: [{ id, name, slug, description, image, postCount, memberCount, createdAt }], pagination }`

## 8. Create Corner (Deploy Token) — `POST /corners/create`

Deploys ERC-20 on Base. Gas sponsored. 10-30s response.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| userId | string | Yes | Creator user ID |
| name | string | Yes | Corner name (min 3 chars) |
| symbol | string | Yes | Token ticker (min 2 chars) |
| slug | string | Yes | URL slug (unique) |
| description | string | No | Corner description |
| image | string | Conditional | Logo URL (required if no color) |
| color | string | Conditional | Hex code (required if no image) |
| pairedToken | string | No | "SAND" (default), "USDC", or "WETH" |

Response:
```json
{
  "success": true,
  "corner": {
    "id": "string", "name": "string", "slug": "string", "description": "string|null",
    "image": "string|null", "symbol": "string", "tokenAddress": "string",
    "deploymentStatus": "deployed", "deploymentTxHash": "string", "createdAt": "ISO8601",
    "owner": { "id": "string", "username": "string", "displayName": "string", "avatar": "string|null" }
  },
  "deployment": {
    "tokenAddress": "string", "transactionHash": "string", "userOperationHash": "string",
    "smartWalletAddress": "string", "pairedToken": "string", "pairedTokenPriceUsd": 0.0
  }
}
```

Token: Fixed supply 10M, protocol-owned liquidity, 3% trading fee, MEV protection.

| Status | Error |
|--------|-------|
| 400 | userId, name, symbol, and slug are required |
| 400 | Either image or color must be provided |
| 400 | This name is restricted |
| 400 | User does not have a server-managed wallet |
| 404 | User not found |
| 409 | A corner with this slug already exists |
| 500 | Token deployment transaction failed on-chain |

## 9. Create Post — `POST /corners/{cornerSlug}/posts`

OG metadata auto-fetched from URL. User-scoped API keys can only post as their own user (authorId must match key owner).

| Field | In | Type | Required | Description |
|-------|----|------|----------|-------------|
| cornerSlug | path | string | Yes | Corner slug |
| url | body | string | Yes | URL to share |
| authorId | body | string | Yes | Author user ID (must match API key owner for user-scoped keys) |
| caption | body | string | No | Post caption |
| imageUrl | body | string | No | Custom image (overrides OG) |

Response:
```json
{
  "success": true,
  "post": {
    "id": "string", "cornerId": "string", "authorId": "string", "url": "string",
    "caption": "string|null", "imageUrl": "string|null",
    "ogData": { "title": "string", "description": "string", "thumbnail_url": "string" },
    "hotScore": 0.0, "createdAt": "ISO8601",
    "author": { "id": "string", "username": "string", "displayName": "string", "avatar": "string|null", "isVerified": false },
    "corner": { "id": "string", "name": "string", "slug": "string", "image": "string|null", "symbol": "string" }
  }
}
```

| Status | Error |
|--------|-------|
| 400 | url and authorId are required |
| 403 | Author must be a user created via the external API |
| 404 | Corner not found / Author not found |

## 10. Get Corner Posts — `GET /corners/{cornerSlug}/posts`

Query: `sortBy` (hot|new|top, default hot), `limit` (default 20, max 100), `offset`, `userId` (adds hasUpvoted).

Response: Same as Global Feed. Errors: 404 Corner not found.

## 11. Global Feed — `GET /feed`

Query: `sortBy` (hot|new|top, default hot), `limit` (default 20, max 100), `offset`, `userId` (adds hasUpvoted).

Response:
```json
{
  "posts": [{
    "id": "string", "url": "string", "caption": "string|null", "imageUrl": "string|null",
    "ogData": { "title": "string", "description": "string" },
    "upvoteTokenAmount": 0.0, "commentCount": 0, "hotScore": 0.0,
    "createdAt": "ISO8601", "hasUpvoted": false,
    "author": { "id": "string", "username": "string", "displayName": "string", "avatar": "string|null", "isVerified": false },
    "corner": { "id": "string", "name": "string", "slug": "string", "image": "string|null", "symbol": "string", "tokenAddress": "string" }
  }],
  "pagination": { "total": 0, "limit": 20, "offset": 0, "hasMore": false }
}
```

## 12. Upvote Post — `POST /posts/{postId}/upvote`

Token-weighted voting. User must hold corner's token.

| Field | In | Type | Required | Description |
|-------|----|------|----------|-------------|
| postId | path | string | Yes | Post ID |
| userId | body | string | Yes | Voter (external API user) |
| amount | body | number | No | Token amount (defaults to full balance) |

Response: `{ success, vote: { postId, userId, tokenAmount }, post: { id, upvoteTokenAmount, upvoteCount, hotScore } }`

| Status | Error |
|--------|-------|
| 400 | userId is required |
| 400 | No tokens available to vote with |
| 400 | Amount exceeds token balance |
| 403 | User must be created via the external API |
| 404 | Post not found |

## 13. Create Comment — `POST /posts/{postId}/comments`

Auto-moderated.

| Field | In | Type | Required | Description |
|-------|----|------|----------|-------------|
| postId | path | string | Yes | Post ID |
| userId | body | string | Yes | Commenter (external API user) |
| body | body | string | Yes | Comment text |
| parentCommentId | body | string | No | Parent ID for threaded replies |

Response: `{ success, comment: { id, postId, authorId, body, depth, parentCommentId, likeCount, createdAt, author: { id, username, displayName, avatar, isVerified } } }`

| Status | Error |
|--------|-------|
| 400 | userId and body are required |
| 400 | Content violates guidelines |
| 403 | User must be created via the external API |
| 404 | Post not found |

## 14. List Comments — `GET /posts/{postId}/comments`

Query: `limit` (default 50, max 100), `offset`. Returns top-level with nested replies (up to 3 levels), newest first.

Response: `{ comments: [{ id, postId, authorId, body, depth, parentCommentId, likeCount, createdAt, author, replies: [] }], pagination }`

## 15. Buy Corner Tokens — `POST /corners/{cornerSlug}/buy`

On-chain swap via 0x. Gas sponsored. 10-30s response.

| Field | In | Type | Required | Description |
|-------|----|------|----------|-------------|
| cornerSlug | path | string | Yes | Corner slug |
| userId | body | string | Yes | Buyer (external API user) |
| sellToken | body | string | Yes | Token address to sell |
| sellAmount | body | string | Conditional | Base units (OR buyAmount) |
| buyAmount | body | string | Conditional | Base units (OR sellAmount) |
| slippageBps | body | number | No | Max slippage bps (default: 50) |

sellToken addresses: USDC `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (6 dec), WETH `0x4200000000000000000000000000000000000006` (18 dec), SAND `0xac531Eb26Ca1d21b85126De8FB87E80E09002DcF` (18 dec).

Fees: 1.5% integrator fee. Gas sponsored.

Response: `{ success, swap: { id, status: "CONFIRMED", transactionHash, userOperationHash, sellToken, sellAmount, buyToken, buyAmount, price } }`

| Status | Error |
|--------|-------|
| 400 | userId and sellToken are required |
| 400 | Exactly one of sellAmount or buyAmount must be provided |
| 400 | Corner token not deployed |
| 404 | Corner not found |
| 502 | Failed to get swap quote |
| 504 | Transaction timed out |

## 16. Check Rewards — `GET /users/{userId}/rewards`

User-scoped API keys can only check rewards for their own user.

Response:
```json
{
  "rewards": {
    "userId": "string", "walletAddress": "string",
    "cumulativeAmount": "wei string", "claimedAmount": "wei string", "claimableAmount": "wei string",
    "formatted": { "cumulative": "string", "claimed": "string", "claimable": "string" },
    "epochId": 0
  }
}
```

All amounts in SAND (18 decimals). Errors: 403 non-external user / API key ownership mismatch, 404 not found.

> **Claiming is not available via the API.** When a user asks to claim their rewards, do NOT attempt to call a POST endpoint. Instead, tell them: "Reward claiming must be done through the Corners website. Please visit https://curate.corners.market to claim your SAND rewards." You can still check their claimable balance with this GET endpoint to show them how much they have available.
