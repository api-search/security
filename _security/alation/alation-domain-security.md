---
api_specs:
- filename: alation-aggregated-context-api-openapi.yml
  format: yaml
  label: Alation Aggregated Context API
  slug: alation-aggregated-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alation/openapi/alation-aggregated-context-api-openapi.yml
- filename: alation-columns-api-openapi.yml
  format: yaml
  label: Alation Columns API
  slug: alation-columns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alation/openapi/alation-columns-api-openapi.yml
- filename: alation-custom-fields-api-openapi.yml
  format: yaml
  label: Alation Custom Fields API
  slug: alation-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alation/openapi/alation-custom-fields-api-openapi.yml
- filename: alation-data-quality-api-openapi.yml
  format: yaml
  label: Alation Data Quality API
  slug: alation-data-quality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alation/openapi/alation-data-quality-api-openapi.yml
- filename: alation-data-sources-api-openapi.yml
  format: yaml
  label: Alation Data Sources API
  slug: alation-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alation/openapi/alation-data-sources-api-openapi.yml
- filename: alation-dataflows-api-openapi.yml
  format: yaml
  label: Alation Dataflows API
  slug: alation-dataflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alation/openapi/alation-dataflows-api-openapi.yml
- filename: alation-glossary-terms-api-openapi.yml
  format: yaml
  label: Alation Glossary Terms API
  slug: alation-glossary-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alation/openapi/alation-glossary-terms-api-openapi.yml
- filename: alation-lineage-api-openapi.yml
  format: yaml
  label: Alation Lineage API
  slug: alation-lineage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alation/openapi/alation-lineage-api-openapi.yml
- filename: alation-policies-api-openapi.yml
  format: yaml
  label: Alation Policies API
  slug: alation-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alation/openapi/alation-policies-api-openapi.yml
- filename: alation-schemas-api-openapi.yml
  format: yaml
  label: Alation Schemas API
  slug: alation-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alation/openapi/alation-schemas-api-openapi.yml
- filename: alation-search-api-openapi.yml
  format: yaml
  label: Alation Search API
  slug: alation-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alation/openapi/alation-search-api-openapi.yml
- filename: alation-tables-api-openapi.yml
  format: yaml
  label: Alation Tables API
  slug: alation-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alation/openapi/alation-tables-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: alation.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - slack
hosts:
- cert_expires: Mar  8 04:02:54 2027 GMT
  host: alation.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 24 23:59:59 2027 GMT
  host: developer.alation.com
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
- host: your-instance.alation.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Alation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alation, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Alation
provider_slug: alation
slug: alation-domain-security
source_filename: alation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alation.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 04:02:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.alation.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: your-instance.alation.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: alation.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alation/security/alation-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Catalog
- Data Governance
- Data Intelligence
- Data Lineage
- Data Quality
- Business Glossary
- Metadata Management
- Artificial Intelligence
---
