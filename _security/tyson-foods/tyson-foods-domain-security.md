---
api_specs:
- filename: tyson-foods-orders-api-openapi.yml
  format: yaml
  label: Tyson Foods Orders API
  slug: tyson-foods-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tyson-foods/openapi/tyson-foods-orders-api-openapi.yml
- filename: tyson-foods-shipments-api-openapi.yml
  format: yaml
  label: Tyson Foods Shipments API
  slug: tyson-foods-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tyson-foods/openapi/tyson-foods-shipments-api-openapi.yml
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
  domain: tysonfoods.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jun 19 23:59:59 2027 GMT
  host: www.tysonfoods.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.tysonfoods.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tyson Foods Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tyson Foods, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Tyson Foods
provider_slug: tyson-foods
slug: tyson-foods-domain-security
source_filename: tyson-foods-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tysonfoods.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: api.tysonfoods.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: tysonfoods.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tyson-foods/security/tyson-foods-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- B2B Integration
- EDI
- Food
- Fortune 100
- Supply Chain
- Food and Beverage
---
