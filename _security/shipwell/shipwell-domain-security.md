---
api_specs:
- filename: shipwell-carriers-api-openapi.yml
  format: yaml
  label: Shipwell Carriers API
  slug: shipwell-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipwell/openapi/shipwell-carriers-api-openapi.yml
- filename: shipwell-orders-api-openapi.yml
  format: yaml
  label: Shipwell Orders API
  slug: shipwell-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipwell/openapi/shipwell-orders-api-openapi.yml
- filename: shipwell-quoting-api-openapi.yml
  format: yaml
  label: Shipwell Quoting API
  slug: shipwell-quoting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipwell/openapi/shipwell-quoting-api-openapi.yml
- filename: shipwell-shipments-api-openapi.yml
  format: yaml
  label: Shipwell Shipments API
  slug: shipwell-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipwell/openapi/shipwell-shipments-api-openapi.yml
- filename: shipwell-events-webhooks-api-openapi.yml
  format: yaml
  label: Shipwell Events & Webhooks API
  slug: shipwell-events-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipwell/openapi/shipwell-events-webhooks-api-openapi.yml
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
  domain: shipwell.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  6 08:44:10 2027 GMT
  host: www.shipwell.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar  9 04:44:02 2027 GMT
  host: docs.shipwell.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 20:20:22 2027 GMT
  host: api.shipwell.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Shipwell Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shipwell, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Shipwell
provider_slug: shipwell
slug: shipwell-domain-security
source_filename: shipwell-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shipwell.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 08:44:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.shipwell.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 04:44:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.shipwell.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 20:20:22 2027 GMT\n  hsts: false\ndomains:\n- domain: shipwell.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shipwell/security/shipwell-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Transportation Management
- TMS
- Freight
- Logistics
- Shipping
- Supply Chain
---
