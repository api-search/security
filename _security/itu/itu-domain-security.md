---
api_specs:
- filename: itu-dashboards-api-openapi.yml
  format: yaml
  label: ITU Dashboards API
  slug: itu-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itu/openapi/itu-dashboards-api-openapi.yml
- filename: itu-data-api-openapi.yml
  format: yaml
  label: ITU Data API
  slug: itu-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itu/openapi/itu-data-api-openapi.yml
- filename: itu-idi-api-openapi.yml
  format: yaml
  label: ITU IDI API
  slug: itu-idi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itu/openapi/itu-idi-api-openapi.yml
- filename: itu-indicators-api-openapi.yml
  format: yaml
  label: ITU Indicators API
  slug: itu-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itu/openapi/itu-indicators-api-openapi.yml
- filename: itu-methodology-api-openapi.yml
  format: yaml
  label: ITU Methodology API
  slug: itu-methodology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itu/openapi/itu-methodology-api-openapi.yml
- filename: itu-proximity-api-openapi.yml
  format: yaml
  label: ITU Proximity API
  slug: itu-proximity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itu/openapi/itu-proximity-api-openapi.yml
- filename: itu-reference-api-openapi.yml
  format: yaml
  label: ITU Reference API
  slug: itu-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itu/openapi/itu-reference-api-openapi.yml
- filename: itu-umc-api-openapi.yml
  format: yaml
  label: ITU UMC API
  slug: itu-umc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itu/openapi/itu-umc-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: itu.int
  spf: true
hosts:
- cert_expires: Feb 14 01:42:12 2027 GMT
  host: www.itu.int
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: datahub.itu.int
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 17 23:59:59 2027 GMT
  host: api.datahub.itu.int
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ITU Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ITU, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ITU
provider_slug: itu
slug: itu-domain-security
source_filename: itu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.itu.int\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 01:42:12 2027 GMT\n  hsts: false\n- host: datahub.itu.int\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: null\n- host: api.datahub.itu.int\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: itu.int\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/itu/security/itu-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Telecommunications
- Global
- Regulator
- Standards
- Spectrum
- Satellite
- Broadband
- ICT Statistics
- Open Data
- United Nations
---
