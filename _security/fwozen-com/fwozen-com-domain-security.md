---
api_specs:
- filename: fwozen-com-api-keys-api-openapi.yml
  format: yaml
  label: Fwozen API keys API
  slug: fwozen-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fwozen-com/openapi/fwozen-com-api-keys-api-openapi.yml
- filename: fwozen-com-audit-api-openapi.yml
  format: yaml
  label: Fwozen Audit API
  slug: fwozen-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fwozen-com/openapi/fwozen-com-audit-api-openapi.yml
- filename: fwozen-com-billing-api-openapi.yml
  format: yaml
  label: Fwozen Billing API
  slug: fwozen-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fwozen-com/openapi/fwozen-com-billing-api-openapi.yml
- filename: fwozen-com-branches-api-openapi.yml
  format: yaml
  label: Fwozen Branches API
  slug: fwozen-com-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fwozen-com/openapi/fwozen-com-branches-api-openapi.yml
- filename: fwozen-com-enforcement-api-openapi.yml
  format: yaml
  label: Fwozen Enforcement API
  slug: fwozen-com-enforcement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fwozen-com/openapi/fwozen-com-enforcement-api-openapi.yml
- filename: fwozen-com-exceptions-api-openapi.yml
  format: yaml
  label: Fwozen Exceptions API
  slug: fwozen-com-exceptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fwozen-com/openapi/fwozen-com-exceptions-api-openapi.yml
- filename: fwozen-com-freezes-api-openapi.yml
  format: yaml
  label: Fwozen Freezes API
  slug: fwozen-com-freezes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fwozen-com/openapi/fwozen-com-freezes-api-openapi.yml
- filename: fwozen-com-organizations-api-openapi.yml
  format: yaml
  label: Fwozen Organizations API
  slug: fwozen-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fwozen-com/openapi/fwozen-com-organizations-api-openapi.yml
- filename: fwozen-com-repositories-api-openapi.yml
  format: yaml
  label: Fwozen Repositories API
  slug: fwozen-com-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fwozen-com/openapi/fwozen-com-repositories-api-openapi.yml
- filename: fwozen-com-schedules-api-openapi.yml
  format: yaml
  label: Fwozen Schedules API
  slug: fwozen-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fwozen-com/openapi/fwozen-com-schedules-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fwozen.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 23 22:11:55 2027 GMT
  host: fwozen.com
  hsts: false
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
- cert_expires: Feb 23 22:11:55 2027 GMT
  host: api.fwozen.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fwozen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fwozen, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Fwozen
provider_slug: fwozen-com
slug: fwozen-com-domain-security
source_filename: fwozen-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fwozen.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 22:11:55 2027 GMT\n  hsts: false\n- host: api.fwozen.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 22:11:55 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: fwozen.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fwozen-com/security/fwozen-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- GitHub
- code freeze
- merge freeze
- deploy gate
- Security
---
