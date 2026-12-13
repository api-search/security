---
api_specs:
- filename: instruqt-openapi-generated.yml
  format: yaml
  label: Instruqt API
  slug: instruqt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instruqt/openapi/_ae-authored/instruqt-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com"
  - 0 issue "amazon.com"
  - 0 iodef "mailto:security@instruqt.com"
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: instruqt.com
  spf: true
hosts:
- cert_expires: Feb  4 12:37:38 2027 GMT
  host: instruqt.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Instruqt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Instruqt, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Instruqt
provider_slug: instruqt
slug: instruqt-domain-security
source_filename: instruqt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: instruqt.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 12:37:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: instruqt.com\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"amazon.com\"\n  - 0 iodef \"mailto:security@instruqt.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/instruqt/security/instruqt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Hands-on
- Developers
- Learning
- Software-as-a-Service
---
