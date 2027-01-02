---
api_specs:
- filename: supercheck-io-ai-sre-api-openapi.yml
  format: yaml
  label: Supercheck AI SRE API
  slug: supercheck-io-ai-sre-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-ai-sre-api-openapi.yml
- filename: supercheck-io-alerts-api-openapi.yml
  format: yaml
  label: Supercheck Alerts API
  slug: supercheck-io-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-alerts-api-openapi.yml
- filename: supercheck-io-audit-api-openapi.yml
  format: yaml
  label: Supercheck Audit API
  slug: supercheck-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-audit-api-openapi.yml
- filename: supercheck-io-authentication-api-openapi.yml
  format: yaml
  label: Supercheck Authentication API
  slug: supercheck-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-authentication-api-openapi.yml
- filename: supercheck-io-jobs-api-openapi.yml
  format: yaml
  label: Supercheck Jobs API
  slug: supercheck-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-jobs-api-openapi.yml
- filename: supercheck-io-monitors-api-openapi.yml
  format: yaml
  label: Supercheck Monitors API
  slug: supercheck-io-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-monitors-api-openapi.yml
- filename: supercheck-io-notifications-api-openapi.yml
  format: yaml
  label: Supercheck Notifications API
  slug: supercheck-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-notifications-api-openapi.yml
- filename: supercheck-io-organizations-api-openapi.yml
  format: yaml
  label: Supercheck Organizations API
  slug: supercheck-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-organizations-api-openapi.yml
- filename: supercheck-io-requirements-api-openapi.yml
  format: yaml
  label: Supercheck Requirements API
  slug: supercheck-io-requirements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-requirements-api-openapi.yml
- filename: supercheck-io-runs-api-openapi.yml
  format: yaml
  label: Supercheck Runs API
  slug: supercheck-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-runs-api-openapi.yml
- filename: supercheck-io-status-pages-api-openapi.yml
  format: yaml
  label: Supercheck Status Pages API
  slug: supercheck-io-status-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-status-pages-api-openapi.yml
- filename: supercheck-io-system-api-openapi.yml
  format: yaml
  label: Supercheck System API
  slug: supercheck-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-system-api-openapi.yml
- filename: supercheck-io-tags-api-openapi.yml
  format: yaml
  label: Supercheck Tags API
  slug: supercheck-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-tags-api-openapi.yml
- filename: supercheck-io-tests-api-openapi.yml
  format: yaml
  label: Supercheck Tests API
  slug: supercheck-io-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-tests-api-openapi.yml
- filename: supercheck-io-trigger-keys-api-openapi.yml
  format: yaml
  label: Supercheck Trigger Keys API
  slug: supercheck-io-trigger-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-trigger-keys-api-openapi.yml
- filename: supercheck-io-variables-api-openapi.yml
  format: yaml
  label: Supercheck Variables API
  slug: supercheck-io-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-variables-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-31'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: supercheck.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 04:49:40 2027 GMT
  host: supercheck.io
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
name: Supercheck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Supercheck, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Supercheck
provider_slug: supercheck-io
slug: supercheck-io-domain-security
source_filename: supercheck-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: supercheck.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 04:49:40 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: supercheck.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-31'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/supercheck-io/security/supercheck-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- OpenSource
- Testing
- Monitoring
- AI
---
