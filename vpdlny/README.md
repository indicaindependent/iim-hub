<div align="center">

# VPDLNY TOOLS

**Open-source intelligence and defence tools . Vulnerable Defense League of NY**

[IIM hub](../README.md) . [osintnet.uk](https://osintnet.uk)

</div>

---

## Who we are

**VPDLNY** is a collective of technologists, artists and researchers in New York City. The mission: use
knowledge and information, never violence, to defend marginalised and vulnerable people against powerful
entities and institutions.

> *Information asymmetry is how the powerful stay powerful. We close the gap.*

## The tools

<sub>Live status measured 2026-12-11 12:10 ET with a plain HTTP request. "Source" means a repository, not a
hosted site.</sub>

**OSINT and intelligence**
- **[WarHeatMap](https://warheatmap.app)**: verified conflict events on one live map. `200`
- **[EdgeIntel](https://intel.osintnet.uk)**: OSINT news aggregation at the edge. `200`
- **[Tuck](https://tuck.osintnet.uk)**: congressional trade disclosures, free. `200`
- **[Skylens](https://skylens.osintnet.uk)**: an engagement-analytics observatory for Bluesky. `200`

**Direct help**
- **[BizHer](https://bizher.osintnet.uk)**: free NY LLC formation for women entrepreneurs. `200` .
  [source](https://github.com/indicaindependent/bizher)

**Open social**
- **[SkyGive](https://skygive.app)**: non-custodial Bitcoin donations, zero fee. `403` to an automated check;
  it may still open in a browser.

**Security**
- **[AXIOM Scanner](https://github.com/indicaindependent/axiom-scanner)**: a free read-only web-security
  scanner. Source.
- **[CF OSINT Toolkit](https://github.com/indicaindependent/cf-osint-toolkit)**: Cloudflare Workers patterns
  for OSINT tools. Source.

## How they're built

Every tool runs on the same stack: Cloudflare Workers, D1, KV and R2 at the edge, Anthropic for reasoning, AT
Protocol for open social, Bitcoin for payments. **No AWS, no GCP, no Azure, no vendor lock-in, no surveillance
capitalism.**

<details>
<summary><b>Deploy one yourself</b></summary>

Each tool deploys as a standalone Cloudflare Worker. Using
[cf-osint-toolkit](https://github.com/indicaindependent/cf-osint-toolkit) as the example:

```bash
git clone https://github.com/indicaindependent/cf-osint-toolkit
cd cf-osint-toolkit
npm install -g wrangler
wrangler login
wrangler d1 create osint-db                  # the bindings that repo's README lists
wrangler kv namespace create OSINT_CACHE
wrangler secret put ANTHROPIC_API_KEY
wrangler deploy
```

You need a free-tier Cloudflare account and an Anthropic API key.
</details>

<details>
<summary><b>The private surfaces</b></summary>

These run the work behind the public tools. They sit behind Cloudflare Access and will not open for you. They
are listed so the shape of the operation is honest. No credentials, thresholds or internal service names are
published.

- `osint.`: research desk. Researches a topic, scores it, then composes and illustrates a post. Driven from
  Telegram.
- `scanner.`: security scanner for Base44 applications. Grades an app and reports what it found.
- `tgscan.`: the Telegram console for the toolkit: run a scan, pull intel, query the WarHeatMap tracker.
- `ghosthunter.`: inauthenticity scoring. Reads an account's posting history and scores entropy, scatter and
  topic coherence, to separate real people from manufactured ones.

<sub>Derived from the deployed code on 2026-09-03. Further internal surfaces are deliberately omitted.</sub>
</details>

## Donations

We don't monetise and we don't accept donations. If you have money to give away, give it to
[Ukraine's defense (UNITED24)](https://u24.gov.ua/donate/defense).

---

<div align="center">
<sub>Staten Island, NYC . Founded 2026 . Building for the vulnerable . Part of the <a href="../README.md">IIM hub</a></sub>
</div>
