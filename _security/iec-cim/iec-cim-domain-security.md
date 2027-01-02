---
api_specs:
- filename: iec-cim-customers-api-openapi.yml
  format: yaml
  label: iec-cim Customers API
  slug: iec-cim-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iec-cim/openapi/iec-cim-customers-api-openapi.yml
- filename: iec-cim-metering-api-openapi.yml
  format: yaml
  label: iec-cim Metering API
  slug: iec-cim-metering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iec-cim/openapi/iec-cim-metering-api-openapi.yml
- filename: iec-cim-network-assets-api-openapi.yml
  format: yaml
  label: iec-cim Network Assets API
  slug: iec-cim-network-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iec-cim/openapi/iec-cim-network-assets-api-openapi.yml
- filename: iec-cim-outages-api-openapi.yml
  format: yaml
  label: iec-cim Outages API
  slug: iec-cim-outages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iec-cim/openapi/iec-cim-outages-api-openapi.yml
- filename: iec-cim-work-orders-api-openapi.yml
  format: yaml
  label: iec-cim Work Orders API
  slug: iec-cim-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iec-cim/openapi/iec-cim-work-orders-api-openapi.yml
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
  domain: iec.ch
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jun 29 11:02:38 2027 GMT
  host: iec.ch
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 29 11:02:38 2027 GMT
  host: www.iec.ch
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Iec Cim Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Iec Cim, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Iec Cim
provider_slug: iec-cim
slug: iec-cim-domain-security
source_filename: iec-cim-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: iec.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 11:02:38 2027 GMT\n  hsts: null\n- host: www.iec.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 11:02:38 2027 GMT\n  hsts: null\ndomains:\n- domain: iec.ch\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/iec-cim/security/iec-cim-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Energy
- Utilities
- Metering
---
