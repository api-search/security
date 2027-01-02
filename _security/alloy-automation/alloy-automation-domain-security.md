---
api_specs:
- filename: alloy-automation-credentials-api-openapi.yml
  format: yaml
  label: Alloy Automation Credentials API
  slug: alloy-automation-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alloy-automation/openapi/alloy-automation-credentials-api-openapi.yml
- filename: alloy-automation-events-api-openapi.yml
  format: yaml
  label: Alloy Automation Events API
  slug: alloy-automation-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alloy-automation/openapi/alloy-automation-events-api-openapi.yml
- filename: alloy-automation-integrations-api-openapi.yml
  format: yaml
  label: Alloy Automation Integrations API
  slug: alloy-automation-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alloy-automation/openapi/alloy-automation-integrations-api-openapi.yml
- filename: alloy-automation-passthrough-api-openapi.yml
  format: yaml
  label: Alloy Automation Passthrough API
  slug: alloy-automation-passthrough-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alloy-automation/openapi/alloy-automation-passthrough-api-openapi.yml
- filename: alloy-automation-users-api-openapi.yml
  format: yaml
  label: Alloy Automation Users API
  slug: alloy-automation-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alloy-automation/openapi/alloy-automation-users-api-openapi.yml
- filename: alloy-automation-analytics-api-openapi.yml
  format: yaml
  label: Alloy Automation Analytics API
  slug: alloy-automation-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alloy-automation/openapi/alloy-automation-analytics-api-openapi.yml
- filename: alloy-automation-headless-api-openapi.yml
  format: yaml
  label: Alloy Automation Headless API
  slug: alloy-automation-headless-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alloy-automation/openapi/alloy-automation-headless-api-openapi.yml
- filename: alloy-automation-installations-api-openapi.yml
  format: yaml
  label: Alloy Automation Installations API
  slug: alloy-automation-installations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alloy-automation/openapi/alloy-automation-installations-api-openapi.yml
- filename: alloy-automation-logs-api-openapi.yml
  format: yaml
  label: Alloy Automation Logs API
  slug: alloy-automation-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alloy-automation/openapi/alloy-automation-logs-api-openapi.yml
- filename: alloy-automation-metadata-api-openapi.yml
  format: yaml
  label: Alloy Automation Metadata API
  slug: alloy-automation-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alloy-automation/openapi/alloy-automation-metadata-api-openapi.yml
- filename: alloy-automation-run-api-openapi.yml
  format: yaml
  label: Alloy Automation Run API
  slug: alloy-automation-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alloy-automation/openapi/alloy-automation-run-api-openapi.yml
- filename: alloy-automation-workflows-api-openapi.yml
  format: yaml
  label: Alloy Automation Workflows API
  slug: alloy-automation-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alloy-automation/openapi/alloy-automation-workflows-api-openapi.yml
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
  domain: runalloy.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - microsoft
hosts:
- cert_expires: Mar  8 23:59:59 2027 GMT
  host: runalloy.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 15:49:41 2027 GMT
  host: docs.runalloy.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 23:59:59 2027 GMT
  host: embedded.runalloy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Alloy Automation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alloy Automation, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Alloy Automation
provider_slug: alloy-automation
slug: alloy-automation-domain-security
source_filename: alloy-automation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: runalloy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:59:59 2027 GMT\n  hsts: false\n- host: docs.runalloy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 15:49:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: embedded.runalloy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: runalloy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - microsoft\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alloy-automation/security/alloy-automation-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- iPaaS
- Integration
- Unified API
- Embedded
- Software-as-a-Service
- Automation
---
