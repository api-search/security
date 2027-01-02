---
api_specs:
- filename: united-states-steel-inventory-api-openapi.yml
  format: yaml
  label: United States Steel Inventory API
  slug: united-states-steel-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-steel/openapi/united-states-steel-inventory-api-openapi.yml
- filename: united-states-steel-orders-api-openapi.yml
  format: yaml
  label: United States Steel Orders API
  slug: united-states-steel-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-steel/openapi/united-states-steel-orders-api-openapi.yml
- filename: united-states-steel-shipments-api-openapi.yml
  format: yaml
  label: United States Steel Shipments API
  slug: united-states-steel-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-steel/openapi/united-states-steel-shipments-api-openapi.yml
- filename: united-states-steel-test-reports-api-openapi.yml
  format: yaml
  label: United States Steel Test Reports API
  slug: united-states-steel-test-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-steel/openapi/united-states-steel-test-reports-api-openapi.yml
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
  domain: ussteel.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 13 23:59:59 2027 GMT
  host: www.ussteel.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: steeltrack.ussteel.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: United States Steel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for United States Steel, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: United States Steel
provider_slug: united-states-steel
slug: united-states-steel-domain-security
source_filename: united-states-steel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ussteel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: steeltrack.ussteel.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ussteel.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/united-states-steel/security/united-states-steel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Steel
- Manufacturing
- Automotive
- Construction
- Energy
- Supply Chain
- Fortune 500
---
