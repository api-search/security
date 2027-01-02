---
api_specs:
- filename: wm-activities-api-openapi.yml
  format: yaml
  label: WM Activities API
  slug: wm-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wm/openapi/wm-activities-api-openapi.yml
- filename: wm-cases-tickets-api-openapi.yml
  format: yaml
  label: WM Cases & Tickets API
  slug: wm-cases-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wm/openapi/wm-cases-tickets-api-openapi.yml
- filename: wm-contacts-api-openapi.yml
  format: yaml
  label: WM Contacts API
  slug: wm-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wm/openapi/wm-contacts-api-openapi.yml
- filename: wm-invoices-balance-api-openapi.yml
  format: yaml
  label: WM Invoices & Balance API
  slug: wm-invoices-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wm/openapi/wm-invoices-balance-api-openapi.yml
- filename: wm-profiles-preferences-api-openapi.yml
  format: yaml
  label: WM Profiles & Preferences API
  slug: wm-profiles-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wm/openapi/wm-profiles-preferences-api-openapi.yml
- filename: wm-service-operations-materials-api-openapi.yml
  format: yaml
  label: WM Service Operations & Materials API
  slug: wm-service-operations-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wm/openapi/wm-service-operations-materials-api-openapi.yml
- filename: wm-service-pricing-api-openapi.yml
  format: yaml
  label: WM Service Pricing API
  slug: wm-service-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wm/openapi/wm-service-pricing-api-openapi.yml
- filename: wm-services-api-openapi.yml
  format: yaml
  label: WM Services API
  slug: wm-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wm/openapi/wm-services-api-openapi.yml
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
  domain: wm.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - dropbox
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 18 16:50:51 2027 GMT
  host: www.wm.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  8 23:59:59 2027 GMT
  host: api.wm.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May  8 23:59:59 2027 GMT
  host: apitest.wm.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WM, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: WM
provider_slug: wm
slug: wm-domain-security
source_filename: wm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 16:50:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.wm.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: false\n- host: apitest.wm.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: wm.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wm/security/wm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Waste Management
- Recycling
- Environmental Services
- Field Service Management
- Logistics
- Account Management
- Enterprise
- B2B
---
