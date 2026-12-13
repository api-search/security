---
api_specs:
- filename: grazzy-openapi-generated.yml
  format: yaml
  label: Grazzy API
  slug: grazzy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grazzy/openapi/_ae-authored/grazzy-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "ssl.com"
  - 0 issue "amazonaws.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: grazzy.com
  spf: true
hosts:
- cert_expires: Jan 18 16:07:52 2027 GMT
  host: www.grazzy.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Grazzy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Grazzy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Grazzy
provider_slug: grazzy
slug: grazzy-domain-security
source_filename: grazzy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.grazzy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 16:07:52 2027 GMT\n  hsts: false\ndomains:\n- domain: grazzy.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/grazzy/security/grazzy-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Fintech
- Digital Payments
- Employee Benefits
- Hospitality
---
