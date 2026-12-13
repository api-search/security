---
api_specs:
- filename: portant-co-openapi-generated.yml
  format: yaml
  label: Portant API
  slug: portant-co-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portant-co/openapi/_ae-authored/portant-co-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: portant.co
  spf: true
hosts:
- cert_expires: Feb 18 14:21:51 2027 GMT
  host: portant.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Portant Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Portant, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Portant
provider_slug: portant-co
slug: portant-co-domain-security
source_filename: portant-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: portant.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 14:21:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: portant.co\n  dnssec: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/portant-co/security/portant-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- HubSpot
- Sales
- Automation
- Documents
---
