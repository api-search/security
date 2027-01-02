---
api_specs:
- filename: aviator-openapi-generated.yml
  format: yaml
  label: Aviator API
  slug: aviator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviator/openapi/_ae-authored/aviator-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "pki.goog"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: aviator.co
  spf: true
hosts:
- cert_expires: Feb 13 12:12:06 2027 GMT
  host: aviator.co
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Aviator Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aviator, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Aviator
provider_slug: aviator
slug: aviator-domain-security
source_filename: aviator-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aviator.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 12:12:06 2027 GMT\n  hsts: false\ndomains:\n- domain: aviator.co\n  dnssec: false\n  caa:\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aviator/security/aviator-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Developer Tools
- Merge Queue
- Code Review
- Continuous Integration
- Release Management
- Stacked Pull Requests
- GraphQL
- Webhook
- Artificial Intelligence
---
