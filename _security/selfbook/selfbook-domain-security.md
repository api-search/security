---
api_specs:
- filename: selfbook-rest-api-openapi.yml
  format: yaml
  label: Selfbook Rest API
  slug: selfbook-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selfbook/openapi/selfbook-rest-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: selfbook.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - docusign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb  8 07:06:37 2027 GMT
  host: selfbook.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Selfbook Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Selfbook, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Selfbook
provider_slug: selfbook
slug: selfbook-domain-security
source_filename: selfbook-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: selfbook.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 07:06:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: selfbook.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/selfbook/security/selfbook-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Hotels
- Payments
- Artificial Intelligence
- Distribution
---
