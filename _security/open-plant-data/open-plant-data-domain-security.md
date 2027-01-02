---
api_specs:
- filename: open-plant-data-company-internal-data-api-openapi.yml
  format: yaml
  label: Open Plant Data Company internal data API
  slug: open-plant-data-company-internal-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-plant-data/openapi/open-plant-data-company-internal-data-api-openapi.yml
- filename: open-plant-data-lists-api-openapi.yml
  format: yaml
  label: Open Plant Data Lists API
  slug: open-plant-data-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-plant-data/openapi/open-plant-data-lists-api-openapi.yml
- filename: open-plant-data-plants-api-openapi.yml
  format: yaml
  label: Open Plant Data Plants API
  slug: open-plant-data-plants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-plant-data/openapi/open-plant-data-plants-api-openapi.yml
- filename: open-plant-data-pos-exports-api-openapi.yml
  format: yaml
  label: Open Plant Data POS Exports API
  slug: open-plant-data-pos-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-plant-data/openapi/open-plant-data-pos-exports-api-openapi.yml
- filename: open-plant-data-pos-templates-api-openapi.yml
  format: yaml
  label: Open Plant Data POS Templates API
  slug: open-plant-data-pos-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-plant-data/openapi/open-plant-data-pos-templates-api-openapi.yml
- filename: open-plant-data-wishlist-api-openapi.yml
  format: yaml
  label: Open Plant Data Wishlist API
  slug: open-plant-data-wishlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-plant-data/openapi/open-plant-data-wishlist-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openplantdata.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 09:58:24 2027 GMT
  host: www.openplantdata.com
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
- cert_expires: Feb 19 09:34:09 2027 GMT
  host: portal.openplantdata.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Open Plant Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open Plant Data, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Open Plant Data
provider_slug: open-plant-data
slug: open-plant-data-domain-security
source_filename: open-plant-data-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openplantdata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 09:58:24 2027 GMT\n  hsts: false\n- host: portal.openplantdata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 09:34:09 2027 GMT\n  hsts: false\ndomains:\n- domain: openplantdata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/open-plant-data/security/open-plant-data-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Horticulture
- Plant Data
- E-Commerce
---
