---
api_specs:
- filename: planzer-io-account-api-openapi.yml
  format: yaml
  label: Planzer.io Account API
  slug: planzer-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planzer-io/openapi/planzer-io-account-api-openapi.yml
- filename: planzer-io-projects-and-tags-api-openapi.yml
  format: yaml
  label: Planzer.io Projects and tags API
  slug: planzer-io-projects-and-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planzer-io/openapi/planzer-io-projects-and-tags-api-openapi.yml
- filename: planzer-io-tasks-api-openapi.yml
  format: yaml
  label: Planzer.io Tasks API
  slug: planzer-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planzer-io/openapi/planzer-io-tasks-api-openapi.yml
- filename: planzer-io-webhooks-api-openapi.yml
  format: yaml
  label: Planzer.io Webhooks API
  slug: planzer-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planzer-io/openapi/planzer-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: planzer.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 21 02:35:36 2027 GMT
  host: planzer.io
  hsts: true
  hsts_max_age: 15552000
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
name: Planzer.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Planzer.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Planzer.io
provider_slug: planzer-io
slug: planzer-io-domain-security
source_filename: planzer-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: planzer.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 02:35:36 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: planzer.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/planzer-io/security/planzer-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Productivity
- Planner
- Calendar
- Time Blocking
---
