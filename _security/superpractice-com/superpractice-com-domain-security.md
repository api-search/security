---
api_specs:
- filename: superpractice-com-openapi-generated.yml
  format: yaml
  label: Superpractice API
  slug: superpractice-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superpractice-com/openapi/_ae-authored/superpractice-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: superpractice.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - openai
  - stripe
  - zoom
hosts:
- cert_expires: Jan 22 18:19:23 2027 GMT
  host: superpractice.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 23:59:49 2027 GMT
  host: docs.superpractice.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 07:29:48 2027 GMT
  host: app.superpractice.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Superpractice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Superpractice, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Superpractice
provider_slug: superpractice-com
slug: superpractice-com-domain-security
source_filename: superpractice-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: superpractice.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 18:19:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.superpractice.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:59:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.superpractice.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 07:29:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: superpractice.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - openai\n  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/superpractice-com/security/superpractice-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Client Acquisition
- AI Marketing
- Legal CRM
- Advertising
- Video Production
- Privacy
---
