---
api_specs:
- filename: persona-accounts-api-openapi.yml
  format: yaml
  label: Persona Accounts API
  slug: persona-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persona/openapi/persona-accounts-api-openapi.yml
- filename: persona-inquiries-api-openapi.yml
  format: yaml
  label: Persona Inquiries API
  slug: persona-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persona/openapi/persona-inquiries-api-openapi.yml
- filename: persona-lists-api-openapi.yml
  format: yaml
  label: Persona Lists API
  slug: persona-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persona/openapi/persona-lists-api-openapi.yml
- filename: persona-reports-api-openapi.yml
  format: yaml
  label: Persona Reports API
  slug: persona-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persona/openapi/persona-reports-api-openapi.yml
- filename: persona-transactions-api-openapi.yml
  format: yaml
  label: Persona Transactions API
  slug: persona-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persona/openapi/persona-transactions-api-openapi.yml
- filename: persona-verifications-api-openapi.yml
  format: yaml
  label: Persona Verifications API
  slug: persona-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persona/openapi/persona-verifications-api-openapi.yml
- filename: persona-webhooks-api-openapi.yml
  format: yaml
  label: Persona Webhooks API
  slug: persona-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persona/openapi/persona-webhooks-api-openapi.yml
- filename: persona-cases-api-openapi.yml
  format: yaml
  label: Persona Cases API
  slug: persona-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persona/openapi/persona-cases-api-openapi.yml
- filename: persona-devices-api-openapi.yml
  format: yaml
  label: Persona Devices API
  slug: persona-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persona/openapi/persona-devices-api-openapi.yml
- filename: persona-documents-api-openapi.yml
  format: yaml
  label: Persona Documents API
  slug: persona-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persona/openapi/persona-documents-api-openapi.yml
- filename: persona-events-api-openapi.yml
  format: yaml
  label: Persona Events API
  slug: persona-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persona/openapi/persona-events-api-openapi.yml
- filename: persona-importers-api-openapi.yml
  format: yaml
  label: Persona Importers API
  slug: persona-importers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persona/openapi/persona-importers-api-openapi.yml
- filename: persona-inquiry-sessions-api-openapi.yml
  format: yaml
  label: Persona Inquiry Sessions API
  slug: persona-inquiry-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persona/openapi/persona-inquiry-sessions-api-openapi.yml
- filename: persona-workflows-api-openapi.yml
  format: yaml
  label: Persona Workflows API
  slug: persona-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persona/openapi/persona-workflows-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: withpersona.com
  spf: true
hosts:
- cert_expires: Feb 16 11:36:07 2027 GMT
  host: withpersona.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 25 21:16:55 2027 GMT
  host: docs.withpersona.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 16 11:36:07 2027 GMT
  host: api.withpersona.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Persona Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Persona, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Persona
provider_slug: persona
slug: persona-domain-security
source_filename: persona-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: withpersona.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 11:36:07 2027 GMT\n  hsts: null\n- host: docs.withpersona.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 21:16:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.withpersona.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 11:36:07 2027 GMT\n  hsts: null\ndomains:\n- domain: withpersona.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/persona/security/persona-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fraud Prevention
- Identity Verification
- KYC
- Verification
- Compliance
---
