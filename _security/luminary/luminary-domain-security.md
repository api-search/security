---
api_specs:
- filename: luminary-documents-api-openapi.yml
  format: yaml
  label: Luminary Documents API
  slug: luminary-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminary/openapi/luminary-documents-api-openapi.yml
- filename: luminary-entities-api-openapi.yml
  format: yaml
  label: Luminary Entities API
  slug: luminary-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminary/openapi/luminary-entities-api-openapi.yml
- filename: luminary-households-api-openapi.yml
  format: yaml
  label: Luminary Households API
  slug: luminary-households-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminary/openapi/luminary-households-api-openapi.yml
- filename: luminary-individuals-api-openapi.yml
  format: yaml
  label: Luminary Individuals API
  slug: luminary-individuals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminary/openapi/luminary-individuals-api-openapi.yml
- filename: luminary-users-api-openapi.yml
  format: yaml
  label: Luminary Users API
  slug: luminary-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminary/openapi/luminary-users-api-openapi.yml
- filename: luminary-valuations-api-openapi.yml
  format: yaml
  label: Luminary Valuations API
  slug: luminary-valuations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminary/openapi/luminary-valuations-api-openapi.yml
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
  domain: withluminary.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 25 11:27:12 2027 GMT
  host: withluminary.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: lum.withluminary.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Luminary Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Luminary, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Luminary
provider_slug: luminary
slug: luminary-domain-security
source_filename: luminary-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: withluminary.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 11:27:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: lum.withluminary.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: withluminary.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/luminary/security/luminary-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Estate Planning
- Wealth Management
- Financial Services
- Legal Tech
- Document AI
- Family Office
- OAuth
- Authentication
---
