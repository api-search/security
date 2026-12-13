---
api_specs:
- filename: bravabase-ai-openapi-generated.yml
  format: yaml
  label: bravabase API
  slug: bravabase-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravabase-ai/openapi/_ae-authored/bravabase-ai-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: bravabase.ai
  spf: true
hosts:
- cert_expires: Mar  2 17:02:26 2027 GMT
  host: bravabase.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  2 14:12:31 2027 GMT
  host: app.bravabase.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: bravabase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for bravabase, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: bravabase
provider_slug: bravabase-ai
slug: bravabase-ai-domain-security
source_filename: bravabase-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bravabase.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 17:02:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.bravabase.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 14:12:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bravabase.ai\n  dnssec: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bravabase-ai/security/bravabase-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Sales
- Lead Generation
- B2B
- Automation
- Company
---
