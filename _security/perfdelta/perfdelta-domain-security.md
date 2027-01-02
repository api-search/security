---
api_specs:
- filename: perfdelta-account-api-openapi.yml
  format: yaml
  label: PerfDelta Account API
  slug: perfdelta-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perfdelta/openapi/perfdelta-account-api-openapi.yml
- filename: perfdelta-budgets-api-openapi.yml
  format: yaml
  label: PerfDelta Budgets API
  slug: perfdelta-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perfdelta/openapi/perfdelta-budgets-api-openapi.yml
- filename: perfdelta-notes-api-openapi.yml
  format: yaml
  label: PerfDelta Notes API
  slug: perfdelta-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perfdelta/openapi/perfdelta-notes-api-openapi.yml
- filename: perfdelta-projects-api-openapi.yml
  format: yaml
  label: PerfDelta Projects API
  slug: perfdelta-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perfdelta/openapi/perfdelta-projects-api-openapi.yml
- filename: perfdelta-reports-api-openapi.yml
  format: yaml
  label: PerfDelta Reports API
  slug: perfdelta-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perfdelta/openapi/perfdelta-reports-api-openapi.yml
- filename: perfdelta-scans-api-openapi.yml
  format: yaml
  label: PerfDelta Scans API
  slug: perfdelta-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perfdelta/openapi/perfdelta-scans-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: perfdelta.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 18:43:44 2027 GMT
  host: perfdelta.com
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PerfDelta Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PerfDelta, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: PerfDelta
provider_slug: perfdelta
slug: perfdelta-domain-security
source_filename: perfdelta-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: perfdelta.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 18:43:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: perfdelta.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/perfdelta/security/perfdelta-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Performance
- Web Vitals
- Page Speed
- Monitoring
---
