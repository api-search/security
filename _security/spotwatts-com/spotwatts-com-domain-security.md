---
api_specs:
- filename: spotwatts-com-now-json-api-openapi.yml
  format: yaml
  label: Spotwatts Now.json API
  slug: spotwatts-com-now-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotwatts-com/openapi/spotwatts-com-now-json-api-openapi.yml
- filename: spotwatts-com-prices-api-openapi.yml
  format: yaml
  label: Spotwatts Prices API
  slug: spotwatts-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotwatts-com/openapi/spotwatts-com-prices-api-openapi.yml
- filename: spotwatts-com-spotwatts-electricity-price-api-api-openapi.yml
  format: yaml
  label: Spotwatts Spotwatts Electricity Price API
  slug: spotwatts-com-spotwatts-electricity-price-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotwatts-com/openapi/spotwatts-com-spotwatts-electricity-price-api-api-openapi.yml
- filename: spotwatts-com-zones-json-api-openapi.yml
  format: yaml
  label: Spotwatts Zones.json API
  slug: spotwatts-com-zones-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotwatts-com/openapi/spotwatts-com-zones-json-api-openapi.yml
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
  domain: spotwatts.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 19:22:12 2027 GMT
  host: spotwatts.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spotwatts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spotwatts, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Spotwatts
provider_slug: spotwatts-com
slug: spotwatts-com-domain-security
source_filename: spotwatts-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spotwatts.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 19:22:12 2027 GMT\n  hsts: false\ndomains:\n- domain: spotwatts.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spotwatts-com/security/spotwatts-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Electricity Prices
- Nord Pool
- Spot Market
---
