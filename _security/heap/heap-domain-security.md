---
api_specs:
- filename: heap-add-account-properties-api-openapi.yml
  format: yaml
  label: Heap Add Account Properties API
  slug: heap-add-account-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heap/openapi/heap-add-account-properties-api-openapi.yml
- filename: heap-add-user-properties-api-openapi.yml
  format: yaml
  label: Heap Add User Properties API
  slug: heap-add-user-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heap/openapi/heap-add-user-properties-api-openapi.yml
- filename: heap-identify-api-openapi.yml
  format: yaml
  label: Heap Identify API
  slug: heap-identify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heap/openapi/heap-identify-api-openapi.yml
- filename: heap-track-api-openapi.yml
  format: yaml
  label: Heap Track API
  slug: heap-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heap/openapi/heap-track-api-openapi.yml
- filename: heap-webhooks-api-openapi.yml
  format: yaml
  label: Heap Webhooks API
  slug: heap-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heap/openapi/heap-webhooks-api-openapi.yml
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
  domain: heap.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: heapanalytics.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - facebook
  - google
  - miro
  - stripe
hosts:
- cert_expires: Jan 17 07:59:43 2027 GMT
  host: www.heap.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 07:38:08 2027 GMT
  host: developers.heap.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar  3 14:05:59 2027 GMT
  host: heapanalytics.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Heap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Heap, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Heap
provider_slug: heap
slug: heap-domain-security
source_filename: heap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.heap.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 07:59:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.heap.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 07:38:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: heapanalytics.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 14:05:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: heap.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: heapanalytics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - miro\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heap/security/heap-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Auto Capture
- Digital Analytics
- Product Analytics
- Session Replay
- User Behavior
---
