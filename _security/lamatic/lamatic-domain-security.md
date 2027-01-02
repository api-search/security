---
api_specs:
- filename: lamatic-openapi-generated.yml
  format: yaml
  label: Lamatic API
  slug: lamatic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lamatic/openapi/_ae-authored/lamatic-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "0 issuewild letsencrypt.org"
  - 0 issue "0 issuewild pki.goog"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: lamatic.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 11:38:27 2027 GMT
  host: lamatic.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lamatic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lamatic, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Lamatic
provider_slug: lamatic
slug: lamatic-domain-security
source_filename: lamatic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lamatic.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 11:38:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: lamatic.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"0 issuewild letsencrypt.org\"\n  - 0 issue \"0 issuewild pki.goog\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lamatic/security/lamatic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- AI Middleware
- Generative AI
- Serverless deployment
- Integration
- Software-as-a-Service
- Enterprise
- Agency
---
