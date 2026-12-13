---
api_specs:
- filename: openverse-audio-api-openapi.yml
  format: yaml
  label: Openverse Audio API
  slug: openverse-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openverse/openapi/openverse-audio-api-openapi.yml
- filename: openverse-auth-api-openapi.yml
  format: yaml
  label: Openverse Auth API
  slug: openverse-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openverse/openapi/openverse-auth-api-openapi.yml
- filename: openverse-images-api-openapi.yml
  format: yaml
  label: Openverse Images API
  slug: openverse-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openverse/openapi/openverse-images-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: openverse.org
  spf: true
hosts:
- cert_expires: Jan 30 16:57:49 2027 GMT
  host: openverse.org
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 30 16:57:49 2027 GMT
  host: api.openverse.org
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Openverse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Openverse, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Openverse
provider_slug: openverse
slug: openverse-domain-security
source_filename: openverse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openverse.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 16:57:49 2027 GMT\n  hsts: null\n- host: api.openverse.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 16:57:49 2027 GMT\n  hsts: false\ndomains:\n- domain: openverse.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openverse/security/openverse-domain-security.yml
summary_line: TLSv1.3
tags:
- Image
- Audio
- Creative Commons
- Open Media
- Search
- Open Data
- Cultural Heritage
- Museums
---
