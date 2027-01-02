---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: nextcenturyspirits.com
  spf: true
hosts:
- cert_expires: Jan 22 07:03:07 2027 GMT
  host: www.nextcenturyspirits.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nextcenturyspirits Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nextcenturyspirits, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nextcenturyspirits
provider_slug: nextcenturyspirits
slug: nextcenturyspirits-domain-security
source_filename: nextcenturyspirits-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nextcenturyspirits.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 07:03:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nextcenturyspirits.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nextcenturyspirits/security/nextcenturyspirits-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Spirits
- Beverages
- Private Label
- Co-Packing
- Ready‑to‑Drink
- Brand Innovation
---
