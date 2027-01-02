---
api_specs:
- filename: spruce-eco-authentication-api-openapi.yml
  format: yaml
  label: Spruce Eco Authentication API
  slug: spruce-eco-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spruce-eco/openapi/spruce-eco-authentication-api-openapi.yml
- filename: spruce-eco-estimates-api-openapi.yml
  format: yaml
  label: Spruce Eco Estimates API
  slug: spruce-eco-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spruce-eco/openapi/spruce-eco-estimates-api-openapi.yml
- filename: spruce-eco-jobs-api-openapi.yml
  format: yaml
  label: Spruce Eco Jobs API
  slug: spruce-eco-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spruce-eco/openapi/spruce-eco-jobs-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: spruce.eco
  spf: true
hosts:
- cert_expires: Mar  8 15:02:01 2027 GMT
  host: spruce.eco
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spruce Eco Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spruce Eco, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Spruce Eco
provider_slug: spruce-eco
slug: spruce-eco-domain-security
source_filename: spruce-eco-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spruce.eco\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 15:02:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: spruce.eco\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spruce-eco/security/spruce-eco-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Heat Pump
- Solar
- Battery
- Installer
- Renewable Energy
---
