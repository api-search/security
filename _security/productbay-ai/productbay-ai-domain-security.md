---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: productbay.ai
  spf: true
hosts:
- cert_expires: Dec 28 17:15:30 2026 GMT
  host: productbay.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Productbay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Productbay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Productbay
provider_slug: productbay-ai
slug: productbay-ai-domain-security
source_filename: productbay-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: productbay.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 17:15:30 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: productbay.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/productbay-ai/security/productbay-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Product Information Management
- Digital Asset Management
- Retail
- Product Data
---
