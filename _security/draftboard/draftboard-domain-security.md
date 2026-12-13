---
api_specs:
- filename: draftboard-openapi-generated.yml
  format: yaml
  label: Draftboard API
  slug: draftboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/draftboard/openapi/_ae-authored/draftboard-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: draftboard.com
  spf: true
hosts:
- cert_expires: Jan 25 01:16:21 2027 GMT
  host: www.draftboard.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Draftboard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Draftboard, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Draftboard
provider_slug: draftboard
slug: draftboard-domain-security
source_filename: draftboard-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.draftboard.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 01:16:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: draftboard.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/draftboard/security/draftboard-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Warm Introductions
- Sales Enablement
- Network-Mapping
- B2B
- Software-as-a-Service
---
