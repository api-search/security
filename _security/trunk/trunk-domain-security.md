---
api_specs:
- filename: trunk-flaky-tests-api-openapi.yml
  format: yaml
  label: Trunk Flaky Tests API
  slug: trunk-flaky-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trunk/openapi/trunk-flaky-tests-api-openapi.yml
- filename: trunk-merge-queue-api-openapi.yml
  format: yaml
  label: Trunk Merge Queue API
  slug: trunk-merge-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trunk/openapi/trunk-merge-queue-api-openapi.yml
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
  domain: trunk.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - stripe
hosts:
- cert_expires: Jun  7 16:36:39 2027 GMT
  host: trunk.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 07:07:11 2027 GMT
  host: docs.trunk.io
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
- cert_expires: May  2 23:59:59 2027 GMT
  host: api.trunk.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Trunk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trunk, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Trunk
provider_slug: trunk
slug: trunk-domain-security
source_filename: trunk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trunk.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 16:36:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.trunk.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 07:07:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.trunk.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: trunk.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trunk/security/trunk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Developer Tools
- CI/CD
- Code Quality
- Flaky Tests
- Merge Queue
- Test Analytics
- Static Analysis
- Webhook
---
