---
api_specs:
- filename: raku-so-entities-api-openapi.yml
  format: yaml
  label: Raku Entities API
  slug: raku-so-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raku-so/openapi/raku-so-entities-api-openapi.yml
- filename: raku-so-memories-api-openapi.yml
  format: yaml
  label: Raku Memories API
  slug: raku-so-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raku-so/openapi/raku-so-memories-api-openapi.yml
- filename: raku-so-search-api-openapi.yml
  format: yaml
  label: Raku Search API
  slug: raku-so-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raku-so/openapi/raku-so-search-api-openapi.yml
- filename: raku-so-system-api-openapi.yml
  format: yaml
  label: Raku System API
  slug: raku-so-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raku-so/openapi/raku-so-system-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: raku.so
  spf: true
hosts:
- cert_expires: Dec 30 01:09:57 2026 GMT
  host: raku.so
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Raku Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Raku, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Raku
provider_slug: raku-so
slug: raku-so-domain-security
source_filename: raku-so-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: raku.so\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 01:09:57 2026 GMT\n  hsts: false\ndomains:\n- domain: raku.so\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/raku-so/security/raku-so-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Visual Inspection
- Platform
- Enterprise
- Australia
---
