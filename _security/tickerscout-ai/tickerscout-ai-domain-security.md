---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: true
  domain: tickerscout.ai
  spf: true
hosts:
- cert_expires: Feb 18 08:23:05 2027 GMT
  host: tickerscout.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ticker Scout Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ticker Scout, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Ticker Scout
provider_slug: tickerscout-ai
slug: tickerscout-ai-domain-security
source_filename: tickerscout-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tickerscout.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 08:23:05 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: tickerscout.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tickerscout-ai/security/tickerscout-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Financial Data
- SEC Filings
- Stock Research
- AI‑Synthesized Data
- Agent‑Native Data
---
