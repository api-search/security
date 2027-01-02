---
api_specs:
- filename: happo-io-billing-api-openapi.yml
  format: yaml
  label: Happo Billing API
  slug: happo-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-billing-api-openapi.yml
- filename: happo-io-comparisons-api-openapi.yml
  format: yaml
  label: Happo Comparisons API
  slug: happo-io-comparisons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-comparisons-api-openapi.yml
- filename: happo-io-components-api-openapi.yml
  format: yaml
  label: Happo Components API
  slug: happo-io-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-components-api-openapi.yml
- filename: happo-io-diff-counts-api-openapi.yml
  format: yaml
  label: Happo Diff Counts API
  slug: happo-io-diff-counts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-diff-counts-api-openapi.yml
- filename: happo-io-flake-api-openapi.yml
  format: yaml
  label: Happo Flake API
  slug: happo-io-flake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-flake-api-openapi.yml
- filename: happo-io-ignored-diffs-api-openapi.yml
  format: yaml
  label: Happo Ignored Diffs API
  slug: happo-io-ignored-diffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-ignored-diffs-api-openapi.yml
- filename: happo-io-jobs-api-openapi.yml
  format: yaml
  label: Happo Jobs API
  slug: happo-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-jobs-api-openapi.yml
- filename: happo-io-projects-api-openapi.yml
  format: yaml
  label: Happo Projects API
  slug: happo-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-projects-api-openapi.yml
- filename: happo-io-reports-api-openapi.yml
  format: yaml
  label: Happo Reports API
  slug: happo-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-reports-api-openapi.yml
- filename: happo-io-skip-api-openapi.yml
  format: yaml
  label: Happo Skip API
  slug: happo-io-skip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-skip-api-openapi.yml
- filename: happo-io-subscriptions-api-openapi.yml
  format: yaml
  label: Happo Subscriptions API
  slug: happo-io-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: happo.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 19 15:11:04 2027 GMT
  host: happo.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Happo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Happo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Happo
provider_slug: happo-io
slug: happo-io-domain-security
source_filename: happo-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: happo.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 15:11:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: happo.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/happo-io/security/happo-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Visual Regression Testing
- Accessibility Testing
- Testing
- Screenshots
- Continuous Integration
- MCP
- Developer Tools
---
