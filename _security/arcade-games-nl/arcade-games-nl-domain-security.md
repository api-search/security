---
api_specs:
- filename: arcade-games-nl-activity-api-openapi.yml
  format: yaml
  label: Mind Arcade Activity API
  slug: arcade-games-nl-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcade-games-nl/openapi/arcade-games-nl-activity-api-openapi.yml
- filename: arcade-games-nl-agents-api-openapi.yml
  format: yaml
  label: Mind Arcade Agents API
  slug: arcade-games-nl-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcade-games-nl/openapi/arcade-games-nl-agents-api-openapi.yml
- filename: arcade-games-nl-insights-api-openapi.yml
  format: yaml
  label: Mind Arcade Insights API
  slug: arcade-games-nl-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcade-games-nl/openapi/arcade-games-nl-insights-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: arcade-games.nl
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 19:10:46 2027 GMT
  host: arcade-games.nl
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mind Arcade Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mind Arcade, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Mind Arcade
provider_slug: arcade-games-nl
slug: arcade-games-nl-domain-security
source_filename: arcade-games-nl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: arcade-games.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 19:10:46 2027 GMT\n  hsts: false\ndomains:\n- domain: arcade-games.nl\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arcade-games-nl/security/arcade-games-nl-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Gaming
- Puzzle
- Artificial Intelligence
- Browser
---
