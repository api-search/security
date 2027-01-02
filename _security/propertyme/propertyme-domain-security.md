---
api_specs:
- filename: propertyme-connection-api-openapi.yml
  format: yaml
  label: PropertyMe Connection API
  slug: propertyme-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertyme/openapi/propertyme-connection-api-openapi.yml
- filename: propertyme-scope-activities-api-openapi.yml
  format: yaml
  label: 'PropertyMe Scope: Activities API'
  slug: propertyme-scope-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertyme/openapi/propertyme-scope-activities-api-openapi.yml
- filename: propertyme-scope-bills-api-openapi.yml
  format: yaml
  label: 'PropertyMe Scope: Bills API'
  slug: propertyme-scope-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertyme/openapi/propertyme-scope-bills-api-openapi.yml
- filename: propertyme-scope-contacts-api-openapi.yml
  format: yaml
  label: 'PropertyMe Scope: Contacts API'
  slug: propertyme-scope-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertyme/openapi/propertyme-scope-contacts-api-openapi.yml
- filename: propertyme-scope-messages-api-openapi.yml
  format: yaml
  label: 'PropertyMe Scope: Messages API'
  slug: propertyme-scope-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertyme/openapi/propertyme-scope-messages-api-openapi.yml
- filename: propertyme-scope-properties-api-openapi.yml
  format: yaml
  label: 'PropertyMe Scope: Properties API'
  slug: propertyme-scope-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertyme/openapi/propertyme-scope-properties-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: propertyme.com.au
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: propertyme.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - openai
  - stripe
hosts:
- cert_expires: Jan 21 20:38:36 2027 GMT
  host: www.propertyme.com.au
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  1 04:42:39 2027 GMT
  host: app.propertyme.com
  hsts: true
  hsts_max_age: 2592000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PropertyMe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PropertyMe, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: PropertyMe
provider_slug: propertyme
slug: propertyme-domain-security
source_filename: propertyme-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.propertyme.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 20:38:36 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: app.propertyme.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 04:42:39 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: propertyme.com.au\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: propertyme.com\n\
  \  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/propertyme/security/propertyme-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Real Estate
- Australia
- Property Management
- Rentals
- PropTech
- Tenancy
- Trust Accounting
- Inspection
- Maintenance
- Documents
- Payments
- New Zealand
---
