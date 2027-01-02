---
api_specs:
- filename: avasis-ai-admin-api-openapi.yml
  format: yaml
  label: Avasis Admin API
  slug: avasis-ai-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avasis-ai/openapi/avasis-ai-admin-api-openapi.yml
- filename: avasis-ai-authors-api-openapi.yml
  format: yaml
  label: Avasis Authors API
  slug: avasis-ai-authors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avasis-ai/openapi/avasis-ai-authors-api-openapi.yml
- filename: avasis-ai-avasis-exchange-api-api-openapi.yml
  format: yaml
  label: Avasis Avasis Exchange API
  slug: avasis-ai-avasis-exchange-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avasis-ai/openapi/avasis-ai-avasis-exchange-api-api-openapi.yml
- filename: avasis-ai-connect-api-openapi.yml
  format: yaml
  label: Avasis Connect API
  slug: avasis-ai-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avasis-ai/openapi/avasis-ai-connect-api-openapi.yml
- filename: avasis-ai-fixes-api-openapi.yml
  format: yaml
  label: Avasis Fixes API
  slug: avasis-ai-fixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avasis-ai/openapi/avasis-ai-fixes-api-openapi.yml
- filename: avasis-ai-leaderboard-api-openapi.yml
  format: yaml
  label: Avasis Leaderboard API
  slug: avasis-ai-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avasis-ai/openapi/avasis-ai-leaderboard-api-openapi.yml
- filename: avasis-ai-problems-api-openapi.yml
  format: yaml
  label: Avasis Problems API
  slug: avasis-ai-problems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avasis-ai/openapi/avasis-ai-problems-api-openapi.yml
- filename: avasis-ai-report-api-openapi.yml
  format: yaml
  label: Avasis Report API
  slug: avasis-ai-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avasis-ai/openapi/avasis-ai-report-api-openapi.yml
- filename: avasis-ai-stats-api-openapi.yml
  format: yaml
  label: Avasis Stats API
  slug: avasis-ai-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avasis-ai/openapi/avasis-ai-stats-api-openapi.yml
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
  domain: avasis.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 07:45:32 2027 GMT
  host: avasis.ai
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
- host: api.avasis.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''api.avasis.'
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Avasis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Avasis, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Avasis
provider_slug: avasis-ai
slug: avasis-ai-domain-security
source_filename: avasis-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: avasis.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 07:45:32 2027 GMT\n  hsts: false\n- host: api.avasis.ai\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''api.avasis.'\n  hsts: null\ndomains:\n- domain: avasis.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/avasis-ai/security/avasis-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Edge Computing
- Privacy
- Research Lab
- Device AI
---
