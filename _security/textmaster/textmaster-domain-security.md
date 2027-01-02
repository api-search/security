---
api_specs:
- filename: textmaster-abilities-api-openapi.yml
  format: yaml
  label: TextMaster Abilities API
  slug: textmaster-abilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmaster/openapi/textmaster-abilities-api-openapi.yml
- filename: textmaster-api-templates-api-openapi.yml
  format: yaml
  label: TextMaster API Templates API
  slug: textmaster-api-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmaster/openapi/textmaster-api-templates-api-openapi.yml
- filename: textmaster-authors-api-openapi.yml
  format: yaml
  label: TextMaster Authors API
  slug: textmaster-authors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmaster/openapi/textmaster-authors-api-openapi.yml
- filename: textmaster-categories-api-openapi.yml
  format: yaml
  label: TextMaster Categories API
  slug: textmaster-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmaster/openapi/textmaster-categories-api-openapi.yml
- filename: textmaster-countries-api-openapi.yml
  format: yaml
  label: TextMaster Countries API
  slug: textmaster-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmaster/openapi/textmaster-countries-api-openapi.yml
- filename: textmaster-documents-api-openapi.yml
  format: yaml
  label: TextMaster Documents API
  slug: textmaster-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmaster/openapi/textmaster-documents-api-openapi.yml
- filename: textmaster-expertises-api-openapi.yml
  format: yaml
  label: TextMaster Expertises API
  slug: textmaster-expertises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmaster/openapi/textmaster-expertises-api-openapi.yml
- filename: textmaster-glossaries-api-openapi.yml
  format: yaml
  label: TextMaster Glossaries API
  slug: textmaster-glossaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmaster/openapi/textmaster-glossaries-api-openapi.yml
- filename: textmaster-invoices-api-openapi.yml
  format: yaml
  label: TextMaster Invoices API
  slug: textmaster-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmaster/openapi/textmaster-invoices-api-openapi.yml
- filename: textmaster-languages-api-openapi.yml
  format: yaml
  label: TextMaster Languages API
  slug: textmaster-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmaster/openapi/textmaster-languages-api-openapi.yml
- filename: textmaster-locales-api-openapi.yml
  format: yaml
  label: TextMaster Locales API
  slug: textmaster-locales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmaster/openapi/textmaster-locales-api-openapi.yml
- filename: textmaster-my-authors-api-openapi.yml
  format: yaml
  label: TextMaster My Authors API
  slug: textmaster-my-authors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmaster/openapi/textmaster-my-authors-api-openapi.yml
- filename: textmaster-negotiated-contracts-api-openapi.yml
  format: yaml
  label: TextMaster Negotiated Contracts API
  slug: textmaster-negotiated-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmaster/openapi/textmaster-negotiated-contracts-api-openapi.yml
- filename: textmaster-projects-api-openapi.yml
  format: yaml
  label: TextMaster Projects API
  slug: textmaster-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmaster/openapi/textmaster-projects-api-openapi.yml
- filename: textmaster-receipts-api-openapi.yml
  format: yaml
  label: TextMaster Receipts API
  slug: textmaster-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmaster/openapi/textmaster-receipts-api-openapi.yml
- filename: textmaster-support-messages-api-openapi.yml
  format: yaml
  label: TextMaster Support Messages API
  slug: textmaster-support-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmaster/openapi/textmaster-support-messages-api-openapi.yml
- filename: textmaster-transactions-api-openapi.yml
  format: yaml
  label: TextMaster Transactions API
  slug: textmaster-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmaster/openapi/textmaster-transactions-api-openapi.yml
- filename: textmaster-uploadproperties-api-openapi.yml
  format: yaml
  label: TextMaster Upload Properties API
  slug: textmaster-uploadproperties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmaster/openapi/textmaster-uploadproperties-api-openapi.yml
- filename: textmaster-users-api-openapi.yml
  format: yaml
  label: TextMaster Users API
  slug: textmaster-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmaster/openapi/textmaster-users-api-openapi.yml
- filename: textmaster-work-templates-api-openapi.yml
  format: yaml
  label: TextMaster Work Templates API
  slug: textmaster-work-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmaster/openapi/textmaster-work-templates-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: textmaster.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  7 10:16:41 2027 GMT
  host: www.textmaster.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 14:45:16 2027 GMT
  host: developer.textmaster.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  7 10:16:41 2027 GMT
  host: api.textmaster.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TextMaster Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TextMaster, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TextMaster
provider_slug: textmaster
slug: textmaster-domain-security
source_filename: textmaster-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.textmaster.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 10:16:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.textmaster.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 14:45:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.textmaster.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 10:16:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: textmaster.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/textmaster/security/textmaster-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Translation
- Localization
- Language Services
- Copywriting
- Proofreading
- Machine Translation
- Content Production
- Translation Memory
- Glossary
- Ecommerce Localization
- Product Information Management
- Webhook
- OAuth
- Software-as-a-Service
- Authentication
---
