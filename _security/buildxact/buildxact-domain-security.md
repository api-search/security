---
api_specs:
- filename: buildxact-webhooks-asyncapi.yml
  format: yaml
  label: Buildxact Webhooks
  slug: buildxact-webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/buildxact/asyncapi/buildxact-webhooks-asyncapi.yml
- filename: buildxact-authentication-api-openapi.yml
  format: yaml
  label: Buildxact Authentication API
  slug: buildxact-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildxact/openapi/buildxact-authentication-api-openapi.yml
- filename: buildxact-estimate-items-api-openapi.yml
  format: yaml
  label: Buildxact Estimate Items API
  slug: buildxact-estimate-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildxact/openapi/buildxact-estimate-items-api-openapi.yml
- filename: buildxact-estimates-api-openapi.yml
  format: yaml
  label: Buildxact Estimates API
  slug: buildxact-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildxact/openapi/buildxact-estimates-api-openapi.yml
- filename: buildxact-tax-context-api-openapi.yml
  format: yaml
  label: Buildxact Tax Context API
  slug: buildxact-tax-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildxact/openapi/buildxact-tax-context-api-openapi.yml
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
  domain: buildxact.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Jan 21 20:09:26 2027 GMT
  host: www.buildxact.com
  hsts: true
  hsts_max_age: 1000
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
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: developer.buildxact.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: api.buildxact.com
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
name: Buildxact Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Buildxact, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Buildxact
provider_slug: buildxact
slug: buildxact-domain-security
source_filename: buildxact-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.buildxact.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 20:09:26 2027 GMT\n  hsts: true\n  hsts_max_age: 1000\n- host: developer.buildxact.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.buildxact.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: buildxact.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  mx: 1\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/buildxact/security/buildxact-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Construction
- Residential Construction
- Construction Management
- Estimating
- Takeoffs
- Job Management
- Project Management
- Quoting
- Scheduling
- Purchase Orders
- Invoicing
- Supplier Integration
- Material Pricing
- Builders
- Remodelers
- Trade
- Software-as-a-Service
- Australia
- Autodesk
---
