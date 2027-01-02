---
api_specs:
- filename: stacker-accounts-api-openapi.yml
  format: yaml
  label: Stacker Accounts API
  slug: stacker-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacker/openapi/stacker-accounts-api-openapi.yml
- filename: stacker-hello-api-openapi.yml
  format: yaml
  label: Stacker Hello API
  slug: stacker-hello-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacker/openapi/stacker-hello-api-openapi.yml
- filename: stacker-objects-api-openapi.yml
  format: yaml
  label: Stacker Objects API
  slug: stacker-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacker/openapi/stacker-objects-api-openapi.yml
- filename: stacker-records-api-openapi.yml
  format: yaml
  label: Stacker Records API
  slug: stacker-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacker/openapi/stacker-records-api-openapi.yml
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
  domain: stacker.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stackerhq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 17 02:39:45 2027 GMT
  host: stacker.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  2 03:01:17 2027 GMT
  host: docs.stackerhq.com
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
- cert_expires: Feb 20 17:43:55 2027 GMT
  host: api.go.stackerhq.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Stacker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stacker, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Stacker
provider_slug: stacker
slug: stacker-domain-security
source_filename: stacker-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stacker.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 02:39:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.stackerhq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 03:01:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.go.stackerhq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 17:43:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stacker.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  mx:\
  \ 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: stackerhq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stacker/security/stacker-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Application Development
- Low-Code
- No-Code
- Portal
- Workflow Automation
---
