# Using a Separate Supabase Database for Indexer

## Why Use a Separate Database?

**Benefits:**
- Clean separation: Indexer data isolated from application data
- Independent management: Can reset indexer DB without affecting app
- Better organization: Clear which data belongs where

**Trade-offs:**
- Need to manage two Supabase projects
- Frontend must query both databases
- Slightly more complex setup

---

## Setup Instructions

### Step 1: Create New Supabase Project

1. **Go to Supabase:**
   - Visit: https://supabase.com/dashboard
   - Click **New project**

2. **Create Project:**
   - **Name**: `bytestrike-indexer`
   - **Database Password**: (save this!)
   - **Region**: Same as your main DB (for lower latency)
   - Click **Create new project**
   - Wait ~2 minutes for setup

3. **Get Credentials:**
   - Once ready, go to **Settings** → **API**
   - Copy:
     - **Project URL**: `https://your-project.supabase.co`
     - **Service Role Key**: `eyJhbG...` (the `service_role` key)

---

### Step 2: Run Migration in New Database

1. **Open SQL Editor:**
   - In your new `bytestrike-indexer` project
   - Click **SQL Editor** → **New query**

2. **Run Migration:**
   - Copy entire contents of: `/supabase/migrations/001_create_market_data_tables.sql`
   - Paste into SQL editor
   - Click **Run**
   - Should see: "Success. No rows returned"

3. **Verify Tables:**
   - Click **Table Editor**
   - Should see 3 tables:
     - `price_snapshots`
     - `swap_events`
     - `market_stats_24h`

---

### Step 3: Deploy Indexer with New Database

**Using Railway CLI:**

```bash
cd indexer

# Set environment variables to use NEW database
railway variables set SUPABASE_URL=https://your-new-project.supabase.co
railway variables set SUPABASE_SERVICE_KEY=your-new-service-role-key

# Deploy
railway up
```

**That's it!** The indexer will now write to the separate database.

---

### Step 4: Update Frontend to Query Indexer Database

You need to update your frontend to query the indexer database for 24h stats.

#### Option A: Query Indexer DB Directly (Simple)

**Update `/src/services/eventIndexer.js`:**

```javascript
import { createClient } from '@supabase/supabase-js';

// INDEXER database (separate)
const INDEXER_SUPABASE_URL = import.meta.env.VITE_INDEXER_SUPABASE_URL;
const INDEXER_SUPABASE_ANON_KEY = import.meta.env.VITE_INDEXER_SUPABASE_ANON_KEY;

// Create separate client for indexer database
const indexerSupabase = createClient(
  INDEXER_SUPABASE_URL,
  INDEXER_SUPABASE_ANON_KEY
);

export async function get24hStats(marketId) {
  const { data, error } = await indexerSupabase
    .from('market_stats_24h')
    .select('*')
    .eq('market_id', marketId)
    .single();

  if (error) {
    console.error('Error fetching 24h stats:', error);
    return null;
  }

  return data;
}
```

**Add to `.env`:**

```bash
# Indexer Database (separate from app DB)
VITE_INDEXER_SUPABASE_URL=https://your-indexer-project.supabase.co
VITE_INDEXER_SUPABASE_ANON_KEY=your-indexer-anon-key
```

**Enable RLS on Indexer Database:**

Since frontend uses the `anon` key, you need to enable Row Level Security:

```sql
-- Run in indexer database SQL Editor
ALTER TABLE market_stats_24h ENABLE ROW LEVEL SECURITY;

-- Allow public read access
CREATE POLICY "Allow public read access"
ON market_stats_24h
FOR SELECT
TO public
USING (true);
```

---

#### Option B: API Endpoint (Advanced)

Create an API endpoint on your backend that queries the indexer DB and returns stats to frontend.

**Not necessary for this use case** - Option A is simpler.

---

### Step 5: Verify Setup

1. **Check Indexer Logs:**
   ```bash
   railway logs --follow
   ```
   Should see data being written to new database

2. **Check Indexer Supabase Tables:**
   - Go to indexer Supabase project
   - **Table Editor** → `price_snapshots`
   - Should see new rows every minute

3. **Check Frontend:**
   - Make sure `.env` has indexer credentials
   - Restart dev server: `npm run dev`
   - Frontend should query indexer DB for 24h stats

---

## Comparison

### Same Database (Current Setup)

```
┌──────────────────────────────┐
│  Supabase (One Database)     │
│  ┌────────────────────────┐  │
│  │  App Tables            │  │
│  │  - users               │  │
│  │  - positions           │  │
│  ├────────────────────────┤  │
│  │  Indexer Tables        │  │
│  │  - price_snapshots     │  │
│  │  - swap_events         │  │
│  │  - market_stats_24h    │  │
│  └────────────────────────┘  │
└──────────────────────────────┘
         ↑
         │ (One connection)
    ┌────┴────┐
    │ Frontend│
    └─────────┘
```

**Environment Variables:**
```bash
# .env (Frontend)
VITE_SUPABASE_URL=https://basxvmmtxwlxylpukqjj.supabase.co
VITE_SUPABASE_ANON_KEY=eyJ...

# Railway (Indexer)
SUPABASE_URL=https://basxvmmtxwlxylpukqjj.supabase.co
SUPABASE_SERVICE_KEY=eyJ...
```

---

### Separate Databases

```
┌──────────────────────────────┐
│  Supabase (App DB)           │
│  - users                     │
│  - positions                 │
└──────────────────────────────┘
         ↑
         │
    ┌────┴────┐
    │ Frontend│──────┐
    └─────────┘      │
                     ↓
┌──────────────────────────────┐
│  Supabase (Indexer DB)       │
│  - price_snapshots           │
│  - swap_events               │
│  - market_stats_24h          │
└──────────────────────────────┘
         ↑
         │
    ┌────┴────┐
    │ Indexer │
    └─────────┘
```

**Environment Variables:**
```bash
# .env (Frontend)
VITE_SUPABASE_URL=https://basxvmmtxwlxylpukqjj.supabase.co
VITE_SUPABASE_ANON_KEY=eyJ...

# ADDITIONAL for indexer DB:
VITE_INDEXER_SUPABASE_URL=https://your-indexer-project.supabase.co
VITE_INDEXER_SUPABASE_ANON_KEY=eyJ...

# Railway (Indexer)
SUPABASE_URL=https://your-indexer-project.supabase.co
SUPABASE_SERVICE_KEY=eyJ...
```

---

## Recommendation

### Use **Same Database** if:
- ✅ You want simplest setup
- ✅ Your app data and indexer data can coexist
- ✅ You don't need to scale databases independently
- ✅ **This is the default and recommended approach**

### Use **Separate Database** if:
- ✅ You want clean separation of concerns
- ✅ You plan to scale indexer independently
- ✅ You want to reset indexer data without affecting app
- ✅ You have many markets (lots of indexer data)

---

## Current Setup

Your code is currently configured for **same database**:

**Indexer** (`indexer/index.js`):
- Reads: `SUPABASE_URL` → `https://basxvmmtxwlxylpukqjj.supabase.co`
- Uses `SUPABASE_SERVICE_KEY` to write

**Frontend** (`src/services/eventIndexer.js`):
- Reads: `VITE_SUPABASE_URL` → `https://basxvmmtxwlxylpukqjj.supabase.co`
- Uses `VITE_SUPABASE_ANON_KEY` to read

**Both point to the same database** - this is the simplest and recommended setup.

---

## Decision Guide

**I recommend sticking with same database** because:
1. Simpler to manage
2. Frontend already configured
3. Sufficient for your use case
4. Can always migrate later if needed

**Only create separate database if:**
- You specifically want isolation
- You're concerned about indexer data growing too large
- You want to experiment without affecting main DB

---

## TL;DR

**Question:** Can I use a separate database?
**Answer:** Yes! But **same database is recommended** for simplicity.

**Current Setup:** Same database (ready to deploy)
**To Switch:** Follow steps above (create new project, update env vars)

**My Recommendation:** Deploy with same database first, migrate later only if needed.
