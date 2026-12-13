---
api_specs:
- filename: theroofinglist-com-contractors-api-openapi.yml
  format: yaml
  label: The Roofing List Contractors API
  slug: theroofinglist-com-contractors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theroofinglist-com/openapi/theroofinglist-com-contractors-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: theroofinglist.com
  spf: true
hosts:
- cert_expires: Jan  2 04:25:40 2027 GMT
  host: theroofinglist.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Roofing List Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Roofing List, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: The Roofing List
provider_slug: theroofinglist-com
slug: theroofinglist-com-domain-security
source_filename: theroofinglist-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: theroofinglist.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 04:25:40 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: theroofinglist.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/theroofinglist-com/security/theroofinglist-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Roofing
- Contractors
- Marketplace
- Homeowners
- Tools
---
