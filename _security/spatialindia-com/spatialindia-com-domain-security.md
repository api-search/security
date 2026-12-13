---
api_specs:
- filename: spatialindia-com-boundaries-api-openapi.yml
  format: yaml
  label: Spatial India Boundaries API
  slug: spatialindia-com-boundaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spatialindia-com/openapi/spatialindia-com-boundaries-api-openapi.yml
- filename: spatialindia-com-districts-api-openapi.yml
  format: yaml
  label: Spatial India Districts API
  slug: spatialindia-com-districts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spatialindia-com/openapi/spatialindia-com-districts-api-openapi.yml
- filename: spatialindia-com-indicators-api-openapi.yml
  format: yaml
  label: Spatial India Indicators API
  slug: spatialindia-com-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spatialindia-com/openapi/spatialindia-com-indicators-api-openapi.yml
- filename: spatialindia-com-openapi-json-api-openapi.yml
  format: yaml
  label: Spatial India Openapi.json API
  slug: spatialindia-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spatialindia-com/openapi/spatialindia-com-openapi-json-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: spatialindia.com
  spf: true
hosts:
- cert_expires: Jan  6 05:57:35 2027 GMT
  host: spatialindia.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spatial India Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spatial India, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Spatial India
provider_slug: spatialindia-com
slug: spatialindia-com-domain-security
source_filename: spatialindia-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spatialindia.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 05:57:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: spatialindia.com\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spatialindia-com/security/spatialindia-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Public Data
- GIS
- Data Platform
- Research
- Government
- NGO
- Media
---
