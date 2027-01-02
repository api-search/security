---
api_specs:
- filename: wievielkostetmeinumzug-de-cbm-api-openapi.yml
  format: yaml
  label: WieVielKostetMeinUmzug.de Cbm API
  slug: wievielkostetmeinumzug-de-cbm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wievielkostetmeinumzug-de/openapi/wievielkostetmeinumzug-de-cbm-api-openapi.yml
- filename: wievielkostetmeinumzug-de-countries-api-openapi.yml
  format: yaml
  label: WieVielKostetMeinUmzug.de Countries API
  slug: wievielkostetmeinumzug-de-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wievielkostetmeinumzug-de/openapi/wievielkostetmeinumzug-de-countries-api-openapi.yml
- filename: wievielkostetmeinumzug-de-health-api-openapi.yml
  format: yaml
  label: WieVielKostetMeinUmzug.de Health API
  slug: wievielkostetmeinumzug-de-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wievielkostetmeinumzug-de/openapi/wievielkostetmeinumzug-de-health-api-openapi.yml
- filename: wievielkostetmeinumzug-de-leads-api-openapi.yml
  format: yaml
  label: WieVielKostetMeinUmzug.de Leads API
  slug: wievielkostetmeinumzug-de-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wievielkostetmeinumzug-de/openapi/wievielkostetmeinumzug-de-leads-api-openapi.yml
- filename: wievielkostetmeinumzug-de-partners-api-openapi.yml
  format: yaml
  label: WieVielKostetMeinUmzug.de Partners API
  slug: wievielkostetmeinumzug-de-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wievielkostetmeinumzug-de/openapi/wievielkostetmeinumzug-de-partners-api-openapi.yml
- filename: wievielkostetmeinumzug-de-pricing-api-openapi.yml
  format: yaml
  label: WieVielKostetMeinUmzug.de Pricing API
  slug: wievielkostetmeinumzug-de-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wievielkostetmeinumzug-de/openapi/wievielkostetmeinumzug-de-pricing-api-openapi.yml
- filename: wievielkostetmeinumzug-de-routes-api-openapi.yml
  format: yaml
  label: WieVielKostetMeinUmzug.de Routes API
  slug: wievielkostetmeinumzug-de-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wievielkostetmeinumzug-de/openapi/wievielkostetmeinumzug-de-routes-api-openapi.yml
- filename: wievielkostetmeinumzug-de-widget-api-openapi.yml
  format: yaml
  label: WieVielKostetMeinUmzug.de Widget API
  slug: wievielkostetmeinumzug-de-widget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wievielkostetmeinumzug-de/openapi/wievielkostetmeinumzug-de-widget-api-openapi.yml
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
  domain: wievielkostetmeinumzug.de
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
- cert_expires: Mar  3 20:10:42 2027 GMT
  host: wievielkostetmeinumzug.de
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  3 20:10:42 2027 GMT
  host: api.wievielkostetmeinumzug.de
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: WieVielKostetMeinUmzug.de Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WieVielKostetMeinUmzug.de, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: WieVielKostetMeinUmzug.de
provider_slug: wievielkostetmeinumzug-de
slug: wievielkostetmeinumzug-de-domain-security
source_filename: wievielkostetmeinumzug-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wievielkostetmeinumzug.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 20:10:42 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.wievielkostetmeinumzug.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 20:10:42 2027 GMT\n  hsts: null\ndomains:\n- domain: wievielkostetmeinumzug.de\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wievielkostetmeinumzug-de/security/wievielkostetmeinumzug-de-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Moving
- Cost Calculator
- Directory
- Guides
---
