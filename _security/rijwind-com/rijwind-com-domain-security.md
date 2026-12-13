---
api_specs:
- filename: rijwind-com-geocoding-api-openapi.yml
  format: yaml
  label: Rijwind Geocoding API
  slug: rijwind-com-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rijwind-com/openapi/rijwind-com-geocoding-api-openapi.yml
- filename: rijwind-com-routing-api-openapi.yml
  format: yaml
  label: Rijwind Routing API
  slug: rijwind-com-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rijwind-com/openapi/rijwind-com-routing-api-openapi.yml
- filename: rijwind-com-static-maps-api-openapi.yml
  format: yaml
  label: Rijwind Static Maps API
  slug: rijwind-com-static-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rijwind-com/openapi/rijwind-com-static-maps-api-openapi.yml
- filename: rijwind-com-tiles-api-openapi.yml
  format: yaml
  label: Rijwind Tiles API
  slug: rijwind-com-tiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rijwind-com/openapi/rijwind-com-tiles-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: true
  domain: rijwind.com
  spf: true
hosts:
- cert_expires: Feb 17 08:34:14 2027 GMT
  host: rijwind.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rijwind Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rijwind, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Rijwind
provider_slug: rijwind-com
slug: rijwind-com-domain-security
source_filename: rijwind-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rijwind.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 08:34:14 2027 GMT\n  hsts: false\ndomains:\n- domain: rijwind.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rijwind-com/security/rijwind-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Mapping
- Geocoding
- Routing
- Location Data
---
