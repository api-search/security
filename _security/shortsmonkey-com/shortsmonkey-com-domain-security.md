---
api_specs:
- filename: shortsmonkey-com-auth-api-openapi.yml
  format: yaml
  label: ShortsMonkey Auth API
  slug: shortsmonkey-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsmonkey-com/openapi/shortsmonkey-com-auth-api-openapi.yml
- filename: shortsmonkey-com-credits-api-openapi.yml
  format: yaml
  label: ShortsMonkey Credits API
  slug: shortsmonkey-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsmonkey-com/openapi/shortsmonkey-com-credits-api-openapi.yml
- filename: shortsmonkey-com-rankings-api-openapi.yml
  format: yaml
  label: ShortsMonkey Rankings API
  slug: shortsmonkey-com-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsmonkey-com/openapi/shortsmonkey-com-rankings-api-openapi.yml
- filename: shortsmonkey-com-videos-api-openapi.yml
  format: yaml
  label: ShortsMonkey Videos API
  slug: shortsmonkey-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsmonkey-com/openapi/shortsmonkey-com-videos-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: shortsmonkey.com
  spf: true
hosts:
- cert_expires: Dec 30 12:05:20 2026 GMT
  host: shortsmonkey.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ShortsMonkey Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ShortsMonkey, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ShortsMonkey
provider_slug: shortsmonkey-com
slug: shortsmonkey-com-domain-security
source_filename: shortsmonkey-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shortsmonkey.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 12:05:20 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: shortsmonkey.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shortsmonkey-com/security/shortsmonkey-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Video Analytics
- YouTube
- Shorts
- Marketing
- Content Creation
---
