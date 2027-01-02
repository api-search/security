---
api_specs:
- filename: namingsignal-com-account-api-openapi.yml
  format: yaml
  label: NamingSignal Account API
  slug: namingsignal-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namingsignal-com/openapi/namingsignal-com-account-api-openapi.yml
- filename: namingsignal-com-brief-api-openapi.yml
  format: yaml
  label: NamingSignal Brief API
  slug: namingsignal-com-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namingsignal-com/openapi/namingsignal-com-brief-api-openapi.yml
- filename: namingsignal-com-check-api-openapi.yml
  format: yaml
  label: NamingSignal Check API
  slug: namingsignal-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namingsignal-com/openapi/namingsignal-com-check-api-openapi.yml
- filename: namingsignal-com-generate-api-openapi.yml
  format: yaml
  label: NamingSignal Generate API
  slug: namingsignal-com-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namingsignal-com/openapi/namingsignal-com-generate-api-openapi.yml
- filename: namingsignal-com-health-api-openapi.yml
  format: yaml
  label: NamingSignal Health API
  slug: namingsignal-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namingsignal-com/openapi/namingsignal-com-health-api-openapi.yml
- filename: namingsignal-com-mcp-api-openapi.yml
  format: yaml
  label: NamingSignal MCP API
  slug: namingsignal-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namingsignal-com/openapi/namingsignal-com-mcp-api-openapi.yml
- filename: namingsignal-com-rank-api-openapi.yml
  format: yaml
  label: NamingSignal Rank API
  slug: namingsignal-com-rank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namingsignal-com/openapi/namingsignal-com-rank-api-openapi.yml
- filename: namingsignal-com-research-api-openapi.yml
  format: yaml
  label: NamingSignal Research API
  slug: namingsignal-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namingsignal-com/openapi/namingsignal-com-research-api-openapi.yml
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
  domain: namingsignal.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 20:27:27 2027 GMT
  host: namingsignal.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: NamingSignal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NamingSignal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: NamingSignal
provider_slug: namingsignal-com
slug: namingsignal-com-domain-security
source_filename: namingsignal-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: namingsignal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 20:27:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: namingsignal.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/namingsignal-com/security/namingsignal-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Naming
- Artificial Intelligence
- Naming Tools
- Domain Check
- Software-as-a-Service
---
