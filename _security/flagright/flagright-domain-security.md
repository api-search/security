---
api_specs:
- filename: flagright-openapi-generated.yml
  format: yaml
  label: Flagright API
  slug: flagright-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flagright/openapi/_ae-authored/flagright-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: flagright.com
  spf: true
hosts:
- cert_expires: Feb  9 23:18:37 2027 GMT
  host: flagright.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Flagright Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flagright, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Flagright
provider_slug: flagright
slug: flagright-domain-security
source_filename: flagright-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flagright.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:18:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: flagright.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flagright/security/flagright-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- AML
- Compliance
- Artificial Intelligence
- Financial Services
---
