---
api_specs:
- filename: guidebook-openapi-generated.yml
  format: yaml
  label: Guidebook API
  slug: guidebook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidebook/openapi/_ae-authored/guidebook-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:security@guidebook.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: guidebook.com
  spf: true
hosts:
- cert_expires: Feb  6 22:22:25 2027 GMT
  host: www.guidebook.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Guidebook Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Guidebook, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Guidebook
provider_slug: guidebook
slug: guidebook-domain-security
source_filename: guidebook-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.guidebook.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 22:22:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: guidebook.com\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:security@guidebook.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/guidebook/security/guidebook-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Mobile App
- Campus
- Event Management
- Higher ED
---
