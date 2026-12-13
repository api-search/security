---
api_specs:
- filename: veabird-com-beach-api-openapi.yml
  format: yaml
  label: Veabird Beach API
  slug: veabird-com-beach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veabird-com/openapi/veabird-com-beach-api-openapi.yml
- filename: veabird-com-host-api-openapi.yml
  format: yaml
  label: Veabird Host API
  slug: veabird-com-host-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veabird-com/openapi/veabird-com-host-api-openapi.yml
- filename: veabird-com-ski-api-openapi.yml
  format: yaml
  label: Veabird Ski API
  slug: veabird-com-ski-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veabird-com/openapi/veabird-com-ski-api-openapi.yml
- filename: veabird-com-trip-api-openapi.yml
  format: yaml
  label: Veabird Trip API
  slug: veabird-com-trip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veabird-com/openapi/veabird-com-trip-api-openapi.yml
- filename: veabird-com-weather-api-openapi.yml
  format: yaml
  label: Veabird Weather API
  slug: veabird-com-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veabird-com/openapi/veabird-com-weather-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: veabird.com
  spf: true
hosts:
- cert_expires: Feb 24 16:42:40 2027 GMT
  host: veabird.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Veabird Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Veabird, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Veabird
provider_slug: veabird-com
slug: veabird-com-domain-security
source_filename: veabird-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: veabird.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 16:42:40 2027 GMT\n  hsts: false\ndomains:\n- domain: veabird.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/veabird-com/security/veabird-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Snow
- Beach
- Resorts
- Weather Data
---
