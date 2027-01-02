---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: shoptiques.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - facebook
  - globalsign
  - google
  - twilio
hosts:
- cert_expires: Jan 25 02:47:59 2027 GMT
  host: shoptiques.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Shoptiques Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shoptiques, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Shoptiques
provider_slug: shoptiques
slug: shoptiques-domain-security
source_filename: shoptiques-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shoptiques.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 02:47:59 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: shoptiques.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - globalsign\n  - google\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shoptiques/security/shoptiques-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- E-Commerce
- Retail
- Marketplace
- Boutiques
- Fashion
- Agentic Commerce
- Shopify
- MCP
- Universal Commerce Protocol
---
