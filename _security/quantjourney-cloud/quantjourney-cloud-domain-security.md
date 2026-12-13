---
api_specs:
- filename: quantjourney-cloud-openapi-generated.yml
  format: yaml
  label: QuantJourney API
  slug: quantjourney-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantjourney-cloud/openapi/_ae-authored/quantjourney-cloud-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: quantjourney.cloud
  spf: true
hosts:
- cert_expires: Dec 24 12:42:40 2026 GMT
  host: quantjourney.cloud
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: QuantJourney Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QuantJourney, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: QuantJourney
provider_slug: quantjourney-cloud
slug: quantjourney-cloud-domain-security
source_filename: quantjourney-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quantjourney.cloud\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 24 12:42:40 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: quantjourney.cloud\n  dnssec: false\n  caa:\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quantjourney-cloud/security/quantjourney-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Investment
- Technology
- Engineering
- Finance
- Platform
---
