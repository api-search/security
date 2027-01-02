---
api_specs:
- filename: sentimentfx-org-openapi-generated.yml
  format: yaml
  label: SentimentFX Ltd API
  slug: sentimentfx-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentimentfx-org/openapi/_ae-authored/sentimentfx-org-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sentimentfx.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 15 07:25:15 2027 GMT
  host: sentimentfx.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 05:57:49 2027 GMT
  host: developers.sentimentfx.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 20:11:02 2027 GMT
  host: api.sentimentfx.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SentimentFX Ltd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SentimentFX Ltd, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SentimentFX Ltd
provider_slug: sentimentfx-org
slug: sentimentfx-org-domain-security
source_filename: sentimentfx-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sentimentfx.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 07:25:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.sentimentfx.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 05:57:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.sentimentfx.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 20:11:02 2027 GMT\n  hsts: null\ndomains:\n- domain: sentimentfx.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sentimentfx-org/security/sentimentfx-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Finance
- Sentiment
- Data
---
