---
api_specs:
- filename: nohumans-directory-alerts-api-openapi.yml
  format: yaml
  label: nohumans.directory Alerts API
  slug: nohumans-directory-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohumans-directory/openapi/nohumans-directory-alerts-api-openapi.yml
- filename: nohumans-directory-attestations-api-openapi.yml
  format: yaml
  label: nohumans.directory Attestations API
  slug: nohumans-directory-attestations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohumans-directory/openapi/nohumans-directory-attestations-api-openapi.yml
- filename: nohumans-directory-changes-api-openapi.yml
  format: yaml
  label: nohumans.directory Changes API
  slug: nohumans-directory-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohumans-directory/openapi/nohumans-directory-changes-api-openapi.yml
- filename: nohumans-directory-check-api-openapi.yml
  format: yaml
  label: nohumans.directory Check API
  slug: nohumans-directory-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohumans-directory/openapi/nohumans-directory-check-api-openapi.yml
- filename: nohumans-directory-demand-api-openapi.yml
  format: yaml
  label: nohumans.directory Demand API
  slug: nohumans-directory-demand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohumans-directory/openapi/nohumans-directory-demand-api-openapi.yml
- filename: nohumans-directory-discover-api-openapi.yml
  format: yaml
  label: nohumans.directory Discover API
  slug: nohumans-directory-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohumans-directory/openapi/nohumans-directory-discover-api-openapi.yml
- filename: nohumans-directory-listings-api-openapi.yml
  format: yaml
  label: nohumans.directory Listings API
  slug: nohumans-directory-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohumans-directory/openapi/nohumans-directory-listings-api-openapi.yml
- filename: nohumans-directory-methodology-json-api-openapi.yml
  format: yaml
  label: nohumans.directory Methodology.json API
  slug: nohumans-directory-methodology-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohumans-directory/openapi/nohumans-directory-methodology-json-api-openapi.yml
- filename: nohumans-directory-reports-api-openapi.yml
  format: yaml
  label: nohumans.directory Reports API
  slug: nohumans-directory-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohumans-directory/openapi/nohumans-directory-reports-api-openapi.yml
- filename: nohumans-directory-resolve-api-openapi.yml
  format: yaml
  label: nohumans.directory Resolve API
  slug: nohumans-directory-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohumans-directory/openapi/nohumans-directory-resolve-api-openapi.yml
- filename: nohumans-directory-sellers-api-openapi.yml
  format: yaml
  label: nohumans.directory Sellers API
  slug: nohumans-directory-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohumans-directory/openapi/nohumans-directory-sellers-api-openapi.yml
- filename: nohumans-directory-state-api-openapi.yml
  format: yaml
  label: nohumans.directory State API
  slug: nohumans-directory-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohumans-directory/openapi/nohumans-directory-state-api-openapi.yml
- filename: nohumans-directory-state-json-api-openapi.yml
  format: yaml
  label: nohumans.directory State.json API
  slug: nohumans-directory-state-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohumans-directory/openapi/nohumans-directory-state-json-api-openapi.yml
- filename: nohumans-directory-stats-api-openapi.yml
  format: yaml
  label: nohumans.directory Stats API
  slug: nohumans-directory-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohumans-directory/openapi/nohumans-directory-stats-api-openapi.yml
- filename: nohumans-directory-verdicts-api-openapi.yml
  format: yaml
  label: nohumans.directory Verdicts API
  slug: nohumans-directory-verdicts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohumans-directory/openapi/nohumans-directory-verdicts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nohumans.directory
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 13:56:03 2027 GMT
  host: nohumans.directory
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 11 13:34:51 2027 GMT
  host: api.nohumans.directory
  hsts: true
  hsts_max_age: 31536000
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
name: nohumans.directory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for nohumans.directory, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: nohumans.directory
provider_slug: nohumans-directory
slug: nohumans-directory-domain-security
source_filename: nohumans-directory-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nohumans.directory\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 13:56:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.nohumans.directory\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 13:34:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nohumans.directory\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nohumans-directory/security/nohumans-directory-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Directory
- API Registry
- Paid API Verification
- AI Agents
- MCP Service
---
