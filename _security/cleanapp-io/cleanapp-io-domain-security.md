---
api_specs:
- filename: cleanapp-io-agent-reports-api-openapi.yml
  format: yaml
  label: CleanApp Agent Reports API
  slug: cleanapp-io-agent-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanapp-io/openapi/cleanapp-io-agent-reports-api-openapi.yml
- filename: cleanapp-io-agent-reports-batchsubmit-api-openapi.yml
  format: yaml
  label: CleanApp Agent Reports:batchSubmit API
  slug: cleanapp-io-agent-reports-batchsubmit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanapp-io/openapi/cleanapp-io-agent-reports-batchsubmit-api-openapi.yml
- filename: cleanapp-io-agent-reports-submit-api-openapi.yml
  format: yaml
  label: CleanApp Agent Reports:submit API
  slug: cleanapp-io-agent-reports-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanapp-io/openapi/cleanapp-io-agent-reports-submit-api-openapi.yml
- filename: cleanapp-io-agents-api-openapi.yml
  format: yaml
  label: CleanApp Agents API
  slug: cleanapp-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanapp-io/openapi/cleanapp-io-agents-api-openapi.yml
- filename: cleanapp-io-fetchers-api-openapi.yml
  format: yaml
  label: CleanApp Fetchers API
  slug: cleanapp-io-fetchers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanapp-io/openapi/cleanapp-io-fetchers-api-openapi.yml
- filename: cleanapp-io-public-api-openapi.yml
  format: yaml
  label: CleanApp Public API
  slug: cleanapp-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanapp-io/openapi/cleanapp-io-public-api-openapi.yml
- filename: cleanapp-io-reports-bulkingest-api-openapi.yml
  format: yaml
  label: CleanApp Reports:bulk Ingest API
  slug: cleanapp-io-reports-bulkingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanapp-io/openapi/cleanapp-io-reports-bulkingest-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cleanapp.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 19:34:26 2027 GMT
  host: cleanapp.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CleanApp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CleanApp, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CleanApp
provider_slug: cleanapp-io
slug: cleanapp-io-domain-security
source_filename: cleanapp-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cleanapp.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 19:34:26 2027 GMT\n  hsts: false\ndomains:\n- domain: cleanapp.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cleanapp-io/security/cleanapp-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Reporting
- Civic Technology
- Incident Reporting
- Accessibility
- MCP
- AI Agents
- Maps
---
