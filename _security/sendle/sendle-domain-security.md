---
api_specs:
- filename: sendle-orders-api-openapi.yml
  format: yaml
  label: Sendle Orders API
  slug: sendle-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendle/openapi/sendle-orders-api-openapi.yml
- filename: sendle-products-api-openapi.yml
  format: yaml
  label: Sendle Products & Quoting API
  slug: sendle-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendle/openapi/sendle-products-api-openapi.yml
- filename: sendle-tracking-api-openapi.yml
  format: yaml
  label: Sendle Tracking API
  slug: sendle-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendle/openapi/sendle-tracking-api-openapi.yml
- filename: sendle-manifests-api-openapi.yml
  format: yaml
  label: Sendle Shipping Manifests API
  slug: sendle-manifests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendle/openapi/sendle-manifests-api-openapi.yml
- filename: sendle-utility-api-openapi.yml
  format: yaml
  label: Sendle Utility API
  slug: sendle-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendle/openapi/sendle-utility-api-openapi.yml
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
  domain: sendle.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 20 00:20:29 2027 GMT
  host: www.sendle.com
  hsts: false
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
- host: api.sendle.com
  https: false
  https_record:
    present: false
- host: sandbox.sendle.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sendle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sendle, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sendle
provider_slug: sendle
slug: sendle-domain-security
source_filename: sendle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sendle.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 00:20:29 2027 GMT\n  hsts: false\n- host: api.sendle.com\n  https_record:\n    present: false\n  https: false\n- host: sandbox.sendle.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: sendle.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sendle/security/sendle-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Shipping
- Logistics
- Last Mile Delivery
- Parcel
- E-Commerce
- Carbon Neutral
- Small Business
- Australia
- United States
- Canada
---
