---
api_specs:
- filename: systemprompt-io-discovery-api-openapi.yml
  format: yaml
  label: systemprompt.io Discovery API
  slug: systemprompt-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/systemprompt-io/openapi/systemprompt-io-discovery-api-openapi.yml
- filename: systemprompt-io-health-api-openapi.yml
  format: yaml
  label: systemprompt.io Health API
  slug: systemprompt-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/systemprompt-io/openapi/systemprompt-io-health-api-openapi.yml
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
  domain: systemprompt.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 09:19:24 2027 GMT
  host: systemprompt.io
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
- host: api.systemprompt.io
  https: false
  https_record:
    present: false
- host: api-sandbox.systemprompt.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: systemprompt.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for systemprompt.io, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: systemprompt.io
provider_slug: systemprompt-io
slug: systemprompt-io-domain-security
source_filename: systemprompt-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: systemprompt.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 09:19:24 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.systemprompt.io\n  https_record:\n    present: false\n  https: false\n- host: api-sandbox.systemprompt.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: systemprompt.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/systemprompt-io/security/systemprompt-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Governance
- Enterprise
- Self-Hosted
---
