---
api_specs:
- filename: verantis-ai-check-api-openapi.yml
  format: yaml
  label: Verantis Check API
  slug: verantis-ai-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verantis-ai/openapi/verantis-ai-check-api-openapi.yml
- filename: verantis-ai-entities-api-openapi.yml
  format: yaml
  label: Verantis Entities API
  slug: verantis-ai-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verantis-ai/openapi/verantis-ai-entities-api-openapi.yml
- filename: verantis-ai-operators-api-openapi.yml
  format: yaml
  label: Verantis Operators API
  slug: verantis-ai-operators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verantis-ai/openapi/verantis-ai-operators-api-openapi.yml
- filename: verantis-ai-overview-api-openapi.yml
  format: yaml
  label: Verantis Overview API
  slug: verantis-ai-overview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verantis-ai/openapi/verantis-ai-overview-api-openapi.yml
- filename: verantis-ai-services-api-openapi.yml
  format: yaml
  label: Verantis Services API
  slug: verantis-ai-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verantis-ai/openapi/verantis-ai-services-api-openapi.yml
- filename: verantis-ai-stats-api-openapi.yml
  format: yaml
  label: Verantis Stats API
  slug: verantis-ai-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verantis-ai/openapi/verantis-ai-stats-api-openapi.yml
- filename: verantis-ai-verdict-api-openapi.yml
  format: yaml
  label: Verantis Verdict API
  slug: verantis-ai-verdict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verantis-ai/openapi/verantis-ai-verdict-api-openapi.yml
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
  domain: verantis.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 20:02:36 2027 GMT
  host: verantis.ai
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
- cert_expires: Mar  8 11:29:44 2027 GMT
  host: app.verantis.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Verantis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Verantis, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Verantis
provider_slug: verantis-ai
slug: verantis-ai-domain-security
source_filename: verantis-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: verantis.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 20:02:36 2027 GMT\n  hsts: false\n- host: app.verantis.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 11:29:44 2027 GMT\n  hsts: null\ndomains:\n- domain: verantis.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/verantis-ai/security/verantis-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Payments
- Directory
- Machine Payments
---
