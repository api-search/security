---
api_specs:
- filename: inrix-accounts-api-openapi.yml
  format: yaml
  label: INRIX Accounts API
  slug: inrix-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inrix/openapi/inrix-accounts-api-openapi.yml
- filename: inrix-application-api-openapi.yml
  format: yaml
  label: INRIX Application API
  slug: inrix-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inrix/openapi/inrix-application-api-openapi.yml
- filename: inrix-auth-api-openapi.yml
  format: yaml
  label: INRIX Auth API
  slug: inrix-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inrix/openapi/inrix-auth-api-openapi.yml
- filename: inrix-developer-api-openapi.yml
  format: yaml
  label: INRIX Developer API
  slug: inrix-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inrix/openapi/inrix-developer-api-openapi.yml
- filename: inrix-device-api-openapi.yml
  format: yaml
  label: INRIX Device API
  slug: inrix-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inrix/openapi/inrix-device-api-openapi.yml
- filename: inrix-metadata-api-openapi.yml
  format: yaml
  label: INRIX Metadata API
  slug: inrix-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inrix/openapi/inrix-metadata-api-openapi.yml
- filename: inrix-metrics-api-openapi.yml
  format: yaml
  label: INRIX Metrics API
  slug: inrix-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inrix/openapi/inrix-metrics-api-openapi.yml
- filename: inrix-namespace-management-api-openapi.yml
  format: yaml
  label: INRIX Namespace Management API
  slug: inrix-namespace-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inrix/openapi/inrix-namespace-management-api-openapi.yml
- filename: inrix-user-api-openapi.yml
  format: yaml
  label: INRIX User API
  slug: inrix-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inrix/openapi/inrix-user-api-openapi.yml
- filename: inrix-caniparkhere-api-openapi.yml
  format: yaml
  label: INRIX Caniparkhere API
  slug: inrix-caniparkhere-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inrix/openapi/inrix-caniparkhere-api-openapi.yml
- filename: inrix-openspots-api-openapi.yml
  format: yaml
  label: INRIX Openspots API
  slug: inrix-openspots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inrix/openapi/inrix-openspots-api-openapi.yml
- filename: inrix-application-management-api-openapi.yml
  format: yaml
  label: INRIX Application Management API
  slug: inrix-application-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inrix/openapi/inrix-application-management-api-openapi.yml
- filename: inrix-email-template-api-openapi.yml
  format: yaml
  label: INRIX Email Template API
  slug: inrix-email-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inrix/openapi/inrix-email-template-api-openapi.yml
- filename: inrix-user-group-api-openapi.yml
  format: yaml
  label: INRIX User Group API
  slug: inrix-user-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inrix/openapi/inrix-user-group-api-openapi.yml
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
  domain: inrix.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Feb  7 17:34:40 2027 GMT
  host: inrix.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  5 09:06:36 2027 GMT
  host: docs.inrix.com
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
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: segment-api.inrix.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: INRIX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for INRIX, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: INRIX
provider_slug: inrix
slug: inrix-domain-security
source_filename: inrix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: inrix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 17:34:40 2027 GMT\n  hsts: false\n- host: docs.inrix.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 09:06:36 2027 GMT\n  hsts: false\n- host: segment-api.inrix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: inrix.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n \
  \ dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inrix/security/inrix-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Transportation
- Traffic
- Mobility
- Parking
- Geospatial
- Location Data
- Analytics
- Automotive
- Smart Cities
- Routing
- Connected Vehicles
- Road Network
- Data
- Fleet Management
- Intelligent Transportation Systems
---
