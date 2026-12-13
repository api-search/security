---
api_specs:
- filename: vealth-net-health-api-openapi.yml
  format: yaml
  label: Vealth Health API
  slug: vealth-net-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-health-api-openapi.yml
- filename: vealth-net-labor-api-openapi.yml
  format: yaml
  label: Vealth Labor API
  slug: vealth-net-labor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-labor-api-openapi.yml
- filename: vealth-net-lbc-api-openapi.yml
  format: yaml
  label: Vealth Lbc API
  slug: vealth-net-lbc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-lbc-api-openapi.yml
- filename: vealth-net-michelin-api-openapi.yml
  format: yaml
  label: Vealth Michelin API
  slug: vealth-net-michelin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-michelin-api-openapi.yml
- filename: vealth-net-retire-api-openapi.yml
  format: yaml
  label: Vealth Retire API
  slug: vealth-net-retire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-retire-api-openapi.yml
- filename: vealth-net-sdg-api-openapi.yml
  format: yaml
  label: Vealth Sdg API
  slug: vealth-net-sdg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-sdg-api-openapi.yml
- filename: vealth-net-work-api-openapi.yml
  format: yaml
  label: Vealth Work API
  slug: vealth-net-work-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-work-api-openapi.yml
- filename: vealth-net-x402-api-openapi.yml
  format: yaml
  label: Vealth X402 API
  slug: vealth-net-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-x402-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: vealth.net
  spf: true
hosts:
- cert_expires: Jan 29 00:09:56 2027 GMT
  host: vealth.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vealth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vealth, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vealth
provider_slug: vealth-net
slug: vealth-net-domain-security
source_filename: vealth-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vealth.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 00:09:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vealth.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vealth-net/security/vealth-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Ecological
- Platform
- Coordination
- Sustainable
---
