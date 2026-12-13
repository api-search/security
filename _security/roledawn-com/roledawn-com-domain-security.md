---
api_specs:
- filename: roledawn-com-apps-api-openapi.yml
  format: yaml
  label: RoleDawn Apps API
  slug: roledawn-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roledawn-com/openapi/roledawn-com-apps-api-openapi.yml
- filename: roledawn-com-jobs-api-openapi.yml
  format: yaml
  label: RoleDawn Jobs API
  slug: roledawn-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roledawn-com/openapi/roledawn-com-jobs-api-openapi.yml
- filename: roledawn-com-signals-api-openapi.yml
  format: yaml
  label: RoleDawn Signals API
  slug: roledawn-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roledawn-com/openapi/roledawn-com-signals-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: roledawn.com
  spf: true
hosts:
- cert_expires: Jan  5 15:49:50 2027 GMT
  host: roledawn.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RoleDawn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RoleDawn, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RoleDawn
provider_slug: roledawn-com
slug: roledawn-com-domain-security
source_filename: roledawn-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roledawn.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 15:49:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: roledawn.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roledawn-com/security/roledawn-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Hiring signals
- B2B Sales
---
