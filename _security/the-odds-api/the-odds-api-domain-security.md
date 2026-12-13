---
api_specs:
- filename: the-odds-api-events-api-openapi.yml
  format: yaml
  label: The Odds API Events API
  slug: the-odds-api-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-odds-api/openapi/the-odds-api-events-api-openapi.yml
- filename: the-odds-api-historical-api-openapi.yml
  format: yaml
  label: The Odds API Historical API
  slug: the-odds-api-historical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-odds-api/openapi/the-odds-api-historical-api-openapi.yml
- filename: the-odds-api-odds-api-openapi.yml
  format: yaml
  label: The Odds API Odds API
  slug: the-odds-api-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-odds-api/openapi/the-odds-api-odds-api-openapi.yml
- filename: the-odds-api-participants-api-openapi.yml
  format: yaml
  label: The Odds API Participants API
  slug: the-odds-api-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-odds-api/openapi/the-odds-api-participants-api-openapi.yml
- filename: the-odds-api-scores-api-openapi.yml
  format: yaml
  label: The Odds API Scores API
  slug: the-odds-api-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-odds-api/openapi/the-odds-api-scores-api-openapi.yml
- filename: the-odds-api-sports-api-openapi.yml
  format: yaml
  label: The Odds API Sports API
  slug: the-odds-api-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-odds-api/openapi/the-odds-api-sports-api-openapi.yml
- filename: the-odds-api-historical-events-api-openapi.yml
  format: yaml
  label: The Odds API historical events API
  slug: the-odds-api-historical-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-odds-api/openapi/the-odds-api-historical-events-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: the-odds-api.com
  spf: true
hosts:
- cert_expires: Apr 24 06:13:09 2027 GMT
  host: the-odds-api.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: api.the-odds-api.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: May  9 23:59:59 2027 GMT
  host: ipv6-api.the-odds-api.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: The Odds API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Odds API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: The Odds API
provider_slug: the-odds-api
slug: the-odds-api-domain-security
source_filename: the-odds-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: the-odds-api.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 24 06:13:09 2027 GMT\n  hsts: false\n- host: api.the-odds-api.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: false\n- host: ipv6-api.the-odds-api.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  9 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: the-odds-api.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/the-odds-api/security/the-odds-api-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Betting
- Odds
- Sports
- Scores
- Historical Data
---
