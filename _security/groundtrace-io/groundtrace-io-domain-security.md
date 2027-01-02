---
api_specs:
- filename: groundtrace-io-companies-api-openapi.yml
  format: yaml
  label: Groundtrace Companies API
  slug: groundtrace-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-companies-api-openapi.yml
- filename: groundtrace-io-coverage-api-openapi.yml
  format: yaml
  label: Groundtrace Coverage API
  slug: groundtrace-io-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-coverage-api-openapi.yml
- filename: groundtrace-io-evidence-api-openapi.yml
  format: yaml
  label: Groundtrace Evidence API
  slug: groundtrace-io-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-evidence-api-openapi.yml
- filename: groundtrace-io-keys-api-openapi.yml
  format: yaml
  label: Groundtrace Keys API
  slug: groundtrace-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-keys-api-openapi.yml
- filename: groundtrace-io-ops-api-openapi.yml
  format: yaml
  label: Groundtrace Ops API
  slug: groundtrace-io-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-ops-api-openapi.yml
- filename: groundtrace-io-projects-api-openapi.yml
  format: yaml
  label: Groundtrace Projects API
  slug: groundtrace-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-projects-api-openapi.yml
- filename: groundtrace-io-public-api-openapi.yml
  format: yaml
  label: Groundtrace Public API
  slug: groundtrace-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-public-api-openapi.yml
- filename: groundtrace-io-usage-api-openapi.yml
  format: yaml
  label: Groundtrace Usage API
  slug: groundtrace-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-usage-api-openapi.yml
- filename: groundtrace-io-watch-api-openapi.yml
  format: yaml
  label: Groundtrace Watch API
  slug: groundtrace-io-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-watch-api-openapi.yml
- filename: groundtrace-io-website-api-openapi.yml
  format: yaml
  label: Groundtrace Website API
  slug: groundtrace-io-website-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-website-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: groundtrace.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 20 16:37:57 2027 GMT
  host: groundtrace.io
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
name: Groundtrace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Groundtrace, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Groundtrace
provider_slug: groundtrace-io
slug: groundtrace-io-domain-security
source_filename: groundtrace-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: groundtrace.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 16:37:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: groundtrace.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/groundtrace-io/security/groundtrace-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Construction
- Construction Leads
- Energy
- Data Center
- Infrastructure
- Public Records
- MCP
---
