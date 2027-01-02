---
api_specs:
- filename: rivery-accounts-api-openapi.yml
  format: yaml
  label: Rivery Accounts API
  slug: rivery-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivery/openapi/rivery-accounts-api-openapi.yml
- filename: rivery-activities-api-openapi.yml
  format: yaml
  label: Rivery Activities API
  slug: rivery-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivery/openapi/rivery-activities-api-openapi.yml
- filename: rivery-audit-events-api-openapi.yml
  format: yaml
  label: Rivery Audit Events API
  slug: rivery-audit-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivery/openapi/rivery-audit-events-api-openapi.yml
- filename: rivery-connections-api-openapi.yml
  format: yaml
  label: Rivery Connections API
  slug: rivery-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivery/openapi/rivery-connections-api-openapi.yml
- filename: rivery-data-flows-metadata-api-openapi.yml
  format: yaml
  label: Rivery Data Flows Metadata API
  slug: rivery-data-flows-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivery/openapi/rivery-data-flows-metadata-api-openapi.yml
- filename: rivery-dataframes-api-openapi.yml
  format: yaml
  label: Rivery Dataframes API
  slug: rivery-dataframes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivery/openapi/rivery-dataframes-api-openapi.yml
- filename: rivery-environments-api-openapi.yml
  format: yaml
  label: Rivery Environments API
  slug: rivery-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivery/openapi/rivery-environments-api-openapi.yml
- filename: rivery-logicode-api-openapi.yml
  format: yaml
  label: Rivery Logicode API
  slug: rivery-logicode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivery/openapi/rivery-logicode-api-openapi.yml
- filename: rivery-mcp-api-openapi.yml
  format: yaml
  label: Rivery MCP API
  slug: rivery-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivery/openapi/rivery-mcp-api-openapi.yml
- filename: rivery-operations-api-openapi.yml
  format: yaml
  label: Rivery Operations API
  slug: rivery-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivery/openapi/rivery-operations-api-openapi.yml
- filename: rivery-river-source-api-openapi.yml
  format: yaml
  label: Rivery River Source API
  slug: rivery-river-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivery/openapi/rivery-river-source-api-openapi.yml
- filename: rivery-users-api-openapi.yml
  format: yaml
  label: Rivery Users API
  slug: rivery-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivery/openapi/rivery-users-api-openapi.yml
- filename: rivery-variables-api-openapi.yml
  format: yaml
  label: Rivery Variables API
  slug: rivery-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivery/openapi/rivery-variables-api-openapi.yml
- filename: rivery-dataflows-api-openapi.yml
  format: yaml
  label: Rivery Dataflows API
  slug: rivery-dataflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivery/openapi/rivery-dataflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rivery.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar  7 11:15:06 2027 GMT
  host: rivery.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: console.rivery.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 15 23:59:59 2027 GMT
  host: api.rivery.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rivery Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rivery, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Rivery
provider_slug: rivery
slug: rivery-domain-security
source_filename: rivery-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rivery.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 11:15:06 2027 GMT\n  hsts: false\n- host: console.rivery.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.rivery.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: rivery.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rivery/security/rivery-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Integration
- ELT
- Cloud
- Low-Code
- Boomi
---
