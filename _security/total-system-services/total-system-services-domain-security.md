---
api_specs:
- filename: total-system-services-accounts-api-openapi.yml
  format: yaml
  label: Total System Services Accounts API
  slug: total-system-services-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-system-services/openapi/total-system-services-accounts-api-openapi.yml
- filename: total-system-services-authorization-api-openapi.yml
  format: yaml
  label: Total System Services Authorization API
  slug: total-system-services-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-system-services/openapi/total-system-services-authorization-api-openapi.yml
- filename: total-system-services-capture-api-openapi.yml
  format: yaml
  label: Total System Services Capture API
  slug: total-system-services-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-system-services/openapi/total-system-services-capture-api-openapi.yml
- filename: total-system-services-cards-api-openapi.yml
  format: yaml
  label: Total System Services Cards API
  slug: total-system-services-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-system-services/openapi/total-system-services-cards-api-openapi.yml
- filename: total-system-services-controls-api-openapi.yml
  format: yaml
  label: Total System Services Controls API
  slug: total-system-services-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-system-services/openapi/total-system-services-controls-api-openapi.yml
- filename: total-system-services-disputes-api-openapi.yml
  format: yaml
  label: Total System Services Disputes API
  slug: total-system-services-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-system-services/openapi/total-system-services-disputes-api-openapi.yml
- filename: total-system-services-inquiries-api-openapi.yml
  format: yaml
  label: Total System Services Inquiries API
  slug: total-system-services-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-system-services/openapi/total-system-services-inquiries-api-openapi.yml
- filename: total-system-services-refunds-api-openapi.yml
  format: yaml
  label: Total System Services Refunds API
  slug: total-system-services-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-system-services/openapi/total-system-services-refunds-api-openapi.yml
- filename: total-system-services-transactions-api-openapi.yml
  format: yaml
  label: Total System Services Transactions API
  slug: total-system-services-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-system-services/openapi/total-system-services-transactions-api-openapi.yml
- filename: total-system-services-voids-api-openapi.yml
  format: yaml
  label: Total System Services Voids API
  slug: total-system-services-voids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-system-services/openapi/total-system-services-voids-api-openapi.yml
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
  domain: tsys.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 15:20:17 2027 GMT
  host: www.tsys.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 14 23:59:59 2027 GMT
  host: developers.tsys.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: issuing.api.tsys.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Total System Services Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Total System Services, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Total System Services
provider_slug: total-system-services
slug: total-system-services-domain-security
source_filename: total-system-services-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tsys.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 15:20:17 2027 GMT\n  hsts: null\n- host: developers.tsys.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: issuing.api.tsys.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: tsys.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/total-system-services/security/total-system-services-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Payment Processing
- Card Issuing
- Merchant Services
- Fintech
- Financial Services
- Fortune 1000
---
