---
api_specs:
- filename: opsbrain-io-account-api-openapi.yml
  format: yaml
  label: OpsBrain Account API
  slug: opsbrain-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-account-api-openapi.yml
- filename: opsbrain-io-flags-api-openapi.yml
  format: yaml
  label: OpsBrain Flags API
  slug: opsbrain-io-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-flags-api-openapi.yml
- filename: opsbrain-io-insights-api-openapi.yml
  format: yaml
  label: OpsBrain Insights API
  slug: opsbrain-io-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-insights-api-openapi.yml
- filename: opsbrain-io-members-api-openapi.yml
  format: yaml
  label: OpsBrain Members API
  slug: opsbrain-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-members-api-openapi.yml
- filename: opsbrain-io-runs-api-openapi.yml
  format: yaml
  label: OpsBrain Runs API
  slug: opsbrain-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-runs-api-openapi.yml
- filename: opsbrain-io-suggestions-api-openapi.yml
  format: yaml
  label: OpsBrain Suggestions API
  slug: opsbrain-io-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-suggestions-api-openapi.yml
- filename: opsbrain-io-teams-api-openapi.yml
  format: yaml
  label: OpsBrain Teams API
  slug: opsbrain-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-teams-api-openapi.yml
- filename: opsbrain-io-workflows-api-openapi.yml
  format: yaml
  label: OpsBrain Workflows API
  slug: opsbrain-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: opsbrain.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 21 03:08:46 2027 GMT
  host: opsbrain.io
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
name: OpsBrain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpsBrain, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: OpsBrain
provider_slug: opsbrain-io
slug: opsbrain-io-domain-security
source_filename: opsbrain-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opsbrain.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 03:08:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: opsbrain.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opsbrain-io/security/opsbrain-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- SOP
- Workflows
- Frontline Work
- MCP
- Webhook
- Logistics
- Manufacturing
---
