---
api_specs:
- filename: flyreel-conversation-api-openapi.yml
  format: yaml
  label: Flyreel Conversation API
  slug: flyreel-conversation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flyreel/openapi/flyreel-conversation-api-openapi.yml
- filename: flyreel-inspection-api-openapi.yml
  format: yaml
  label: Flyreel Inspection API
  slug: flyreel-inspection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flyreel/openapi/flyreel-inspection-api-openapi.yml
- filename: flyreel-webhook-api-openapi.yml
  format: yaml
  label: Flyreel Webhook API
  slug: flyreel-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flyreel/openapi/flyreel-webhook-api-openapi.yml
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
  domain: flyreel.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Dec 26 20:36:25 2026 GMT
  host: www.flyreel.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 19 06:05:12 2027 GMT
  host: docs.flyreel.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 09:32:47 2027 GMT
  host: connect.flyreel.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Flyreel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flyreel, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Flyreel
provider_slug: flyreel
slug: flyreel-domain-security
source_filename: flyreel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.flyreel.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 26 20:36:25 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.flyreel.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 06:05:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: connect.flyreel.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 09:32:47 2027 GMT\n  hsts: null\ndomains:\n- domain: flyreel.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flyreel/security/flyreel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Insurance
- Risk Management
- Data
- Analytics
---
