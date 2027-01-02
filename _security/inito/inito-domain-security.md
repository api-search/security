---
api_specs:
- filename: inito-bottomsheets-api-openapi.yml
  format: yaml
  label: Inito Bottomsheets API
  slug: inito-bottomsheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inito/openapi/inito-bottomsheets-api-openapi.yml
- filename: inito-custom-cards-api-openapi.yml
  format: yaml
  label: Inito Custom Cards API
  slug: inito-custom-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inito/openapi/inito-custom-cards-api-openapi.yml
- filename: inito-dyk-notification-api-openapi.yml
  format: yaml
  label: Inito Dyk Notification API
  slug: inito-dyk-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inito/openapi/inito-dyk-notification-api-openapi.yml
- filename: inito-fastapi-api-openapi.yml
  format: yaml
  label: Inito Fast API
  slug: inito-fastapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inito/openapi/inito-fastapi-api-openapi.yml
- filename: inito-format-cycle-api-openapi.yml
  format: yaml
  label: Inito Format Cycle API
  slug: inito-format-cycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inito/openapi/inito-format-cycle-api-openapi.yml
- filename: inito-get-cards-api-openapi.yml
  format: yaml
  label: Inito Get Cards API
  slug: inito-get-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inito/openapi/inito-get-cards-api-openapi.yml
- filename: inito-popup-list-api-openapi.yml
  format: yaml
  label: Inito Popup List API
  slug: inito-popup-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inito/openapi/inito-popup-list-api-openapi.yml
- filename: inito-replacement-cards-api-openapi.yml
  format: yaml
  label: Inito Replacement Cards API
  slug: inito-replacement-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inito/openapi/inito-replacement-cards-api-openapi.yml
- filename: inito-results-ui-api-openapi.yml
  format: yaml
  label: Inito Results Ui API
  slug: inito-results-ui-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inito/openapi/inito-results-ui-api-openapi.yml
- filename: inito-run-tracking-algo-api-openapi.yml
  format: yaml
  label: Inito Run Tracking Algo API
  slug: inito-run-tracking-algo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inito/openapi/inito-run-tracking-algo-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: inito.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jun 10 04:12:31 2027 GMT
  host: www.inito.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 23:59:59 2027 GMT
  host: dev.inito.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Inito Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Inito, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Inito
provider_slug: inito
slug: inito-domain-security
source_filename: inito-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.inito.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 04:12:31 2027 GMT\n  hsts: false\n- host: dev.inito.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: inito.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inito/security/inito-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Fertility
- Health Tech
- Wearables
- Artificial Intelligence
---
