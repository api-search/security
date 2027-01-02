---
api_specs:
- filename: panadata-catalog-api-openapi.yml
  format: yaml
  label: Panadata Catalog API
  slug: panadata-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-catalog-api-openapi.yml
- filename: panadata-context-api-openapi.yml
  format: yaml
  label: Panadata Context API
  slug: panadata-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-context-api-openapi.yml
- filename: panadata-documents-api-openapi.yml
  format: yaml
  label: Panadata Documents API
  slug: panadata-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-documents-api-openapi.yml
- filename: panadata-downloads-api-openapi.yml
  format: yaml
  label: Panadata Downloads API
  slug: panadata-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-downloads-api-openapi.yml
- filename: panadata-entities-api-openapi.yml
  format: yaml
  label: Panadata Entities API
  slug: panadata-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-entities-api-openapi.yml
- filename: panadata-estimates-api-openapi.yml
  format: yaml
  label: Panadata Estimates API
  slug: panadata-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-estimates-api-openapi.yml
- filename: panadata-gov-entities-api-openapi.yml
  format: yaml
  label: Panadata Gov Entities API
  slug: panadata-gov-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-gov-entities-api-openapi.yml
- filename: panadata-missing-records-api-openapi.yml
  format: yaml
  label: Panadata Missing Records API
  slug: panadata-missing-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-missing-records-api-openapi.yml
- filename: panadata-resolve-api-openapi.yml
  format: yaml
  label: Panadata Resolve API
  slug: panadata-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-resolve-api-openapi.yml
- filename: panadata-search-api-openapi.yml
  format: yaml
  label: Panadata Search API
  slug: panadata-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-search-api-openapi.yml
- filename: panadata-update-requests-api-openapi.yml
  format: yaml
  label: Panadata Update Requests API
  slug: panadata-update-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-update-requests-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: panadata.net
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 12:21:34 2027 GMT
  host: www.panadata.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Panadata Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Panadata, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Panadata
provider_slug: panadata
slug: panadata-domain-security
source_filename: panadata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.panadata.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 12:21:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: panadata.net\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/panadata/security/panadata-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Public Records
- KYC
- KYB
- AML
- Due Diligence
- Compliance
- Sanctions Screening
- Corporate Registry
- Panama
- MCP
---
