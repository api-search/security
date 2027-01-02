---
api_specs:
- filename: paigo-customers-api-openapi.yml
  format: yaml
  label: Paigo Customers API
  slug: paigo-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paigo/openapi/paigo-customers-api-openapi.yml
- filename: paigo-dimensions-api-openapi.yml
  format: yaml
  label: Paigo Dimensions API
  slug: paigo-dimensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paigo/openapi/paigo-dimensions-api-openapi.yml
- filename: paigo-invoices-api-openapi.yml
  format: yaml
  label: Paigo Invoices API
  slug: paigo-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paigo/openapi/paigo-invoices-api-openapi.yml
- filename: paigo-measurements-api-openapi.yml
  format: yaml
  label: Paigo Measurements API
  slug: paigo-measurements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paigo/openapi/paigo-measurements-api-openapi.yml
- filename: paigo-offerings-api-openapi.yml
  format: yaml
  label: Paigo Offerings API
  slug: paigo-offerings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paigo/openapi/paigo-offerings-api-openapi.yml
- filename: paigo-settings-api-openapi.yml
  format: yaml
  label: Paigo Settings API
  slug: paigo-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paigo/openapi/paigo-settings-api-openapi.yml
- filename: paigo-usage-api-openapi.yml
  format: yaml
  label: Paigo Usage API
  slug: paigo-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paigo/openapi/paigo-usage-api-openapi.yml
- filename: paigo-webhooks-api-openapi.yml
  format: yaml
  label: Paigo Webhooks API
  slug: paigo-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paigo/openapi/paigo-webhooks-api-openapi.yml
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
  domain: paigo.tech
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.paigo.tech
  https: false
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
- cert_expires: Feb 10 15:32:46 2027 GMT
  host: docs.paigo.tech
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
- host: api.prod.paigo.tech
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Paigo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Paigo, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Paigo
provider_slug: paigo
slug: paigo-domain-security
source_filename: paigo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.paigo.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: false\n- host: docs.paigo.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 15:32:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.prod.paigo.tech\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: paigo.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paigo/security/paigo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Billing
- Usage-Based Billing
- Metering
- Invoicing
- Pricing
- Software-as-a-Service
- Subscription
- Developer Tools
- FinOps
---
