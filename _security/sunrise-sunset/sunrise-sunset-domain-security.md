---
api_specs:
- filename: sunrise-sunset-json-api-openapi.yml
  format: yaml
  label: Sunrise Sunset JSON API
  slug: sunrise-sunset-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunrise-sunset/openapi/sunrise-sunset-json-api-openapi.yml
- filename: sunrise-sunset-sunrise-sunset-org-api-api-openapi.yml
  format: yaml
  label: Sunrise Sunset Sunrise Sunset.org API
  slug: sunrise-sunset-sunrise-sunset-org-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunrise-sunset/openapi/sunrise-sunset-sunrise-sunset-org-api-api-openapi.yml
- filename: sunrise-sunset-json-api-openapi.yml
  format: yaml
  label: Sunrise Sunset JSON API
  slug: sunrise-sunset-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunrise-sunset/openapi/sunrise-sunset-json-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: sunrise-sunset.org
  spf: true
hosts:
- cert_expires: Feb 12 06:31:25 2027 GMT
  host: sunrise-sunset.org
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 12 06:31:25 2027 GMT
  host: api.sunrise-sunset.org
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sunrise Sunset Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sunrise Sunset, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sunrise Sunset
provider_slug: sunrise-sunset
slug: sunrise-sunset-domain-security
source_filename: sunrise-sunset-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sunrise-sunset.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 06:31:25 2027 GMT\n  hsts: false\n- host: api.sunrise-sunset.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 06:31:25 2027 GMT\n  hsts: false\ndomains:\n- domain: sunrise-sunset.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sunrise-sunset/security/sunrise-sunset-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Sunrise
- Sunset
- Solar
- Astronomy
- Twilight
- Weather
- Geolocation
- Free
- Public APIs
---
