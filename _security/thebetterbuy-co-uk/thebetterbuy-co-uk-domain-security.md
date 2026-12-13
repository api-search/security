---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: thebetterbuy.co.uk
  spf: true
hosts:
- cert_expires: Dec 25 10:25:51 2026 GMT
  host: thebetterbuy.co.uk
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TheBetterBuy Ltd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TheBetterBuy Ltd, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: TheBetterBuy Ltd
provider_slug: thebetterbuy-co-uk
slug: thebetterbuy-co-uk-domain-security
source_filename: thebetterbuy-co-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thebetterbuy.co.uk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 25 10:25:51 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: thebetterbuy.co.uk\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thebetterbuy-co-uk/security/thebetterbuy-co-uk-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Price Comparison
- Price Tracking
- Retail
- Product Recommendations
---
