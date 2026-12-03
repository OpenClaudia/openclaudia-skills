---
name: domain-authority-check
description: "Compare the domain authority, global rank and referring domains of up to 10 sites, and pull one site's link profile (top linked pages, anchor texts, strongest referring domains, outbound hosts, social profiles, schema types). Free, no API key, no signup. Use when the user asks 'what is the domain authority of X', 'compare authority of X and Y', 'how strong is this domain', 'who links to X', 'top anchors for X', or wants to size up competitors' link strength."
allowed-tools: Bash
---

# Domain Authority Check

Size up how strong a domain is in links, and compare it with competitors, from a free public link graph of about 224 million sites. Three calls, all keyless:

- **Compare**: authority score, global rank and referring domains for 1 to 10 domains in one call.
- **Profile**: one domain's link profile: its most linked pages, top anchor texts, outbound hosts, social profiles and schema.org types.
- **Referring domains**: the 25 strongest sites linking to one domain, with how many of their pages link to it.

**Disclosure:** contributed by SpecStream. Backed by the free public tools API at `https://api.specstream.ai/v1/public/tools/` (the same endpoints behind the tools at https://specstream.ai/tools). No API key, no account and no card for any call in this skill.

## When to use this skill

- "What's the domain authority of example.com?"
- "Compare ahrefs.com, semrush.com and moz.com by authority"
- "How strong is my site's link profile against these competitors?"
- "Which pages on X get the most links?" / "What anchor text do people use for X?"
- "Who are the strongest sites linking to X?" (backlink gap research, link prospecting)

## Limits (read before calling)

- **10 runs per day and 3 per minute, per IP address, shared across all three calls.** One compare call covers up to 10 domains, so always batch domains into a single compare call instead of looping.
- Plan the calls before running them. A typical competitor check is 1 compare call plus 1 or 2 profile calls.
- Each response carries `data.remaining` (runs left today) and `data.limit`. Report `remaining` to the user at the end.

## What this skill does

1. Collect the domains from the user. Bare domains (`example.com`) and full URLs (`https://www.example.com/pricing`) both work: the API strips the scheme, path and a leading `www.`.
2. For two or more domains, or any "how strong" question, run **Compare** once with all of them.
3. If the user wants depth on one domain (its pages, anchors, who links to it), run **Profile** and, when they ask who links to it, **Referring domains**.
4. Present the results as a markdown table, strongest first, then a short read of what stands out (the gap between the user's site and the leader, the pages that pull the links, the anchor mix).

### 1. Compare (1 to 10 domains)

```bash
curl -s -X POST https://api.specstream.ai/v1/public/tools/authority \
  -H 'content-type: application/json' \
  -d '{"domains":["ahrefs.com","semrush.com","moz.com"]}' --max-time 30
```

Response (real, trimmed to one result):

```json
{
  "ok": true,
  "data": {
    "count": 3,
    "authority_sites": 223881184,
    "results": [
      {
        "domain": "semrush.com",
        "known": true,
        "authority_raw": 46661,
        "domain_authority": 71.2,
        "global_rank": 254,
        "referring_domains": 49492,
        "outbound_hosts": 5000
      }
    ],
    "remaining": 9,
    "limit": 10
  }
}
```

- `domain_authority`: 0 to 100, from the link graph (`authority_raw` is the same score on a 0 to 65535 scale). This is SpecStream's own score. It is **not** Moz DA or Ahrefs DR, so do not mix it with those numbers in one column.
- `global_rank`: position among all `authority_sites` by authority. Lower is stronger.
- `referring_domains`: distinct sites with at least one page linking to the domain.
- `outbound_hosts`: distinct hosts the domain's pages link out to, capped at 5,000.
- `known: false` means the domain is not in the link graph: `domain_authority` is `0.0`, `global_rank` and `authority_raw` are `null`. Say "not in the index" rather than "authority 0".

Sort table rows by `domain_authority`, highest first:

```bash
... | jq -r '.data.results | sort_by(-.domain_authority)[] | [.domain, .domain_authority, (.global_rank // "n/a"), .referring_domains] | @tsv'
```

### 2. Profile (one domain)

```bash
curl -s -X POST https://api.specstream.ai/v1/public/tools/site-intel \
  -H 'content-type: application/json' \
  -d '{"domain":"moz.com"}' --max-time 30
```

Fields in `data` (each seen on a live response):

| Field | Meaning |
|-------|---------|
| `held` | `false` when the index holds nothing on the domain; every other field is then empty or zero |
| `domain_authority`, `global_rank`, `referring_domains`, `outbound_hosts` | Same as in Compare |
| `profile` | `name`, `title` (front page title), `front_url`, `pages_indexed` |
| `top_pages` | Up to 5 `{url, referring_domains}`: the domain's most linked pages |
| `top_anchors` | Up to 10 `{text, referring_domains}`: the anchor texts other sites use for it |
| `linked_pages` | How many of its pages have at least one outside link |
| `outbound` | Up to 15 `{host, pages}`: hosts it links to most, with how many of its pages link there |
| `social` | `{network, host}` for social profiles it links to (Facebook, X, LinkedIn, Instagram, YouTube and others) |
| `contacts_published` | Count per kind of contact the site publishes, e.g. `{"email": 8}`. Counts only, no values |
| `schema` | `total` structured items, `types` as `{type, count}`, and up to 8 `items` as `{type, name, url}` |

Useful reads: `top_pages` shows which content earns the links, `top_anchors` shows branded vs keyword anchors, `outbound` shows partners and platforms.

### 3. Referring domains (one domain)

```bash
curl -s -X POST https://api.specstream.ai/v1/public/tools/backlinks \
  -H 'content-type: application/json' \
  -d '{"domain":"moz.com"}' --max-time 30
```

Use these fields in `data`:

- `referring_domains`: up to 25 `{domain, domain_authority, pages_to_target, outside_hosts}`, strongest first. `pages_to_target` is how many of that site's pages link to the domain.
- `referring_sites`: total count of referring sites.
- `top_anchors`: up to 20 `{text, referring_domains}`.
- `domain_authority`, `global_rank`, `pages_indexed`, `held`: as above.

For a backlink gap, run this for the user's site and one competitor (2 runs), then list the competitor's referring domains that are missing from the user's list.

## Errors

| HTTP | Body | What to do |
|------|------|------------|
| 422 | `{"ok":false,"error":{"code":"invalid_domain",...}}` | A value is not a public domain (a typo, `localhost`, a private IP). Fix the input; this does not use a run |
| 400 | `{"error":{"code":"unsupported_query",...}}` | The JSON body is missing `domain`, or `domains` has more than 10 entries. Fix the request; this does not use a run |
| 429 | `{"ok":false,"error":{"code":"rate_limited",...}}` | Limit reached. A 429 can come from the per-minute limit as well as the daily one, so wait 60 seconds and retry once. If it is still 429, tell the user today's free runs on this connection are used up and stop. The message also mentions signing up, which this skill does not need, so do not pass that part on. Do not retry in a loop |
| 503 | `{"ok":false,"error":{"code":"upstream_unavailable",...}}` | Compare and Profile only: the index is briefly unavailable. Retry once after a few seconds, then report it |

## Notes

- **Privacy:** only the domain names you pass are sent, to `api.specstream.ai`. Nothing else from the user's project leaves the machine.
- Scores move as the link graph is rebuilt; treat them as a current snapshot.
- For a domain the user owns, their own Search Console links report is the ground truth for who links to them; this skill is for comparing against sites they do not own.
