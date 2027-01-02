---
api_specs:
- filename: cumbuca-openapi-generated.yml
  format: yaml
  label: Cumbuca API
  slug: cumbuca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cumbuca/openapi/_ae-authored/cumbuca-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "awstrust.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: cumbuca.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: juspay.io
  spf: true
hosts:
- cert_expires: Feb  6 03:29:48 2027 GMT
  host: cumbuca.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  6 05:06:23 2027 GMT
  host: www.cumbuca.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 12 23:59:59 2027 GMT
  host: docs.juspay.io
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cumbuca Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cumbuca, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cumbuca
provider_slug: cumbuca
slug: cumbuca-domain-security
source_filename: cumbuca-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cumbuca.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 03:29:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.cumbuca.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 05:06:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.juspay.io\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 12 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: cumbuca.com\n  dnssec: false\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n- domain: juspay.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cumbuca/security/cumbuca-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Open Finance
- Pix
- Payments
- Banking
- Brazil
- Open Banking
- Financial Data
- MCP
---
