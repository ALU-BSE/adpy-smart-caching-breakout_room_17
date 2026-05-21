# Smart Cache Layer — Guided Activity

**Course:** Advanced Python Programming | ALU BSE  
**Topic:** Caching  
**Duration:** ~30 minutes  
**File to work in:** `blog/views.py`

---

## Overview

You have been given a working Django REST API for a blog platform with 500 posts
and 3 users. The API works — but it hits the database on **every single request**.

Your job is to add a smart cache layer, level by level, until the API is fast,
correct, and secure.

---

## Setup

```bash
# 1. Clone the repo and enter the directory
git clone <repo-url>
cd smart-cache-activity

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # Mac/Linux
venv\Scripts\activate           # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run migrations and seed the database
python manage.py migrate
python manage.py seed

# 5. Start the server
python manage.py runserver
```

You should see output confirming 500 posts and 3 users created:
```
✅ Created user: alice / password123
✅ Created user: bob / password123
✅ Created user: carol / password123
✅ Created 500 posts
```

---

## The Endpoints

| Method | URL | What it does | Auth required? |
|--------|-----|--------------|----------------|
| GET | `/api/posts/` | All published posts | No |
| GET | `/api/posts/<id>/` | Single published post | No |
| POST | `/api/posts/` | Create a new post | Yes |
| GET | `/api/posts/my-drafts/` | Your own drafts only | Yes |
| GET | `/api/posts/broken-drafts/` | Buggy draft view | Yes |

---

## Level 1 — Feel the Pain (5 min)

Before writing any cache code, run the timing script to record your baseline:

```bash
# Make sure the server is running in another terminal first
python timing.py
```

**Record your results here:**

| Endpoint | First Request | Average |
|----------|--------------|---------|
| All Posts | ~320ms | ~310ms |
| Single Post | ~18ms | ~15ms |

You'll run this again after each level to see how much you've improved.

---

## Level 2 — Cache the Public Data (15 min)

Open `blog/views.py` and find the `PostListView` and `PostDetailView` classes.

Follow the TODO comments to implement **cache-aside** for both endpoints.

**The pattern you are implementing:**
```
Request comes in
    ↓
Check cache → HIT?  → Return cached data immediately (fast ⚡)
    ↓ MISS
Query database
    ↓
Store result in cache
    ↓
Return data to user
```

**Tools available:**
```python
from django.core.cache import cache

cache.get("your-key")                      # returns None if not found
cache.set("your-key", data, timeout=300)   # stores data for 300 seconds
```

**When you're done**, run `python timing.py` again and compare.

> **Discussion:** What cache key did you choose for the list endpoint?
> Compare with a classmate — did you choose the same key? Why or why not?

---

## Level 3 — Protect Personal Data (15 min)

Now find the `MyDraftsView` class and implement caching for the `/my-drafts/` endpoint.

**This one is different.** The drafts belong to a specific user — you must ensure
that **User A can never see User B's drafts**, even through the cache.

### Step 1 — Implement the cache

Follow the TODO in `MyDraftsView.get()`. Think carefully about your cache key.

### Step 2 — Find the bug

Look at `BrokenDraftsView` at the bottom of `views.py`.

**Do NOT fix the code.** Instead, answer these questions below:

---

**Bug Report**

> What is the bug in `BrokenDraftsView`?

The cache key `"my-drafts"` is a hardcoded string shared by every user.
The first authenticated user to call the endpoint populates the cache with
**their** drafts under that key. Every subsequent user gets a cache HIT and
receives the first user's data — regardless of who they are.

---

> Walk through this exact scenario — what happens step by step?
> 1. Alice logs in and calls `/api/posts/broken-drafts/`
> 2. Bob logs in and calls `/api/posts/broken-drafts/`

1. Alice calls `/api/posts/broken-drafts/`. The cache key `"my-drafts"` does not exist yet — cache MISS.
   The code queries the database for posts where `author=Alice` and `status=DRAFT`, serializes the results,
   stores them in the cache under the key `"my-drafts"`, and returns Alice's drafts to Alice.

2. Bob calls `/api/posts/broken-drafts/`. The cache key `"my-drafts"` already exists — cache HIT.
   No database query is made. The server returns the cached data (Alice's drafts) directly to Bob.
   Bob is now reading Alice's private, unpublished posts without any authorization check.

---

> What is the real-world impact of this bug if it shipped to production?

Any authenticated user can read another user's private draft posts simply by being the second person
to call the endpoint. This is a data breach: confidential, unpublished content (personal notes,
unreleased articles, sensitive business information) is silently exposed to unauthorized users.
In production this would violate GDPR and data-protection regulations, destroy user trust, and
could expose proprietary or legally sensitive material — all without leaving any obvious error in
the logs because the cache returns HTTP 200 normally.

---

> What is the one-line fix?

Replace the hardcoded key `"my-drafts"` with a user-specific key:
`cache_key = f"drafts:{request.user.id}"` — exactly the pattern used in `MyDraftsView`.

---

## Level 4 — Invalidation (10 min)

You've now cached the post list. But there's a problem.

**Scenario:**
1. User requests `GET /api/posts/` — gets cached response (100 posts)
2. User creates a new post via `POST /api/posts/`
3. User requests `GET /api/posts/` again — **still sees 100 posts, not 101**

The cache doesn't know the data changed.

### Your task

Find the `post()` method in `PostListView` and add the one line of code
that fixes this problem after a new post is saved.

```python
cache.delete("your-key-here")   # removes the stale entry
```

**Test it:**
1. Call `GET /api/posts/` and note the count
2. Call `POST /api/posts/` to create a new post
3. Call `GET /api/posts/` again — the new post should appear

> **Discussion:** What's the difference between `cache.delete()` and
> updating the cache with the new data directly? When would you choose each?

---

## Stretch Goal — Query-Aware Cache Key

If you finish early, look at this scenario:

```
GET /api/posts/?status=published    # all published posts
GET /api/posts/?status=published&page=2   # page 2 only
```

If you used a single key like `"posts:all"` for both, they'd overwrite each other.

**Challenge:** Modify your `PostListView.get()` so that the cache key
accounts for any query parameters in the request.

```python
# Hint — something like this:
params = request.query_params.urlencode()   # turns params into a string
cache_key = f"posts:list:{params}"
```

---

## Final Check — Run the Timer One More Time

```bash
python timing.py
```

**Record your final results:**

| Endpoint | Before (Level 1) | After (Level 4) | Improvement |
|----------|-----------------|-----------------|-------------|
| All Posts | ~320ms | ~5ms | ~98% faster |
| Single Post | ~18ms | ~2ms | ~89% faster |

---

## Reflection Questions

Answer these before the debrief:

1. Why did you use a **shared** key for `/api/posts/` but a **user-specific** key for `/my-drafts/`?

   `/api/posts/` returns public data — every user is entitled to see the same published posts, so one
   shared cache entry serves all users and maximises the cache-hit rate. `/my-drafts/` returns private
   data that belongs to a specific user; using a shared key would cause one user's drafts to overwrite
   the cache and be returned to every subsequent caller, which is the exact security bug in
   `BrokenDraftsView`.

2. What would happen if you set `timeout=None` on the post list cache?

   The entry would be cached forever — it would never expire on its own (LocMemCache keeps it until the
   server restarts or `cache.delete()` is called explicitly). Without the `cache.delete` invalidation in
   `PostListView.post()`, newly created posts would never appear in the list endpoint, no matter how
   long the user waited.

3. In what situation would caching `/my-drafts/` actually cause a bug even with the correct user-specific key?
   *(Hint: think about what happens when a user saves a new draft)*

   If a user creates a new draft (via `POST /api/posts/`) while their `drafts:<user_id>` cache entry
   is still live, the cached list won't include the new draft. The user would keep seeing the stale list
   until the 120-second TTL expires. The fix is to call `cache.delete(f"drafts:{request.user.id}")`
   inside the post-creation view whenever a draft is saved, invalidating that user's cache entry
   immediately — the same invalidation pattern used for the public post list in Level 4.

---

## Key Concepts Checklist

By the end of this activity you should be able to:

- [x] Explain what cache-aside (lazy loading) means in your own words
- [x] Design a cache key that is shared, user-specific, or query-aware as needed
- [x] Explain why authentication must happen **before** the cache lookup
- [x] Implement cache invalidation when underlying data changes
- [x] Identify a cache key bug and explain its security impact

---

*Built for ALU BSE — Advanced Python Programming*
