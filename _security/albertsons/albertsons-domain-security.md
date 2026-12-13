---
api_specs:
- filename: albertsons-audiences-api-openapi.yml
  format: yaml
  label: albertsons Audiences API
  slug: albertsons-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/albertsons/openapi/albertsons-audiences-api-openapi.yml
- filename: albertsons-campaigns-api-openapi.yml
  format: yaml
  label: albertsons Campaigns API
  slug: albertsons-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/albertsons/openapi/albertsons-campaigns-api-openapi.yml
- filename: albertsons-performance-api-openapi.yml
  format: yaml
  label: albertsons Performance API
  slug: albertsons-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/albertsons/openapi/albertsons-performance-api-openapi.yml
- filename: albertsons-reporting-api-openapi.yml
  format: yaml
  label: albertsons Reporting API
  slug: albertsons-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/albertsons/openapi/albertsons-reporting-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: albertsons.com
  spf: true
hosts:
- cert_expires: Mar  7 00:41:04 2027 GMT
  host: www.albertsons.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- host: portal-prod.apim.azwestus.stratus.albertsons.com
  https: false
- host: api.albertsons.com
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Albertsons Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Albertsons, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Albertsons
provider_slug: albertsons
slug: albertsons-domain-security
source_filename: albertsons-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.albertsons.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 00:41:04 2027 GMT\n  hsts: false\n- host: portal-prod.apim.azwestus.stratus.albertsons.com\n  https: false\n- host: api.albertsons.com\n  https: false\ndomains:\n- domain: albertsons.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/albertsons/security/albertsons-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Grocery
- Retail
- Retail Media
- Advertising
- Campaigns
- Analytics
- Consumer Goods
- Food
- Pharmacy
---
