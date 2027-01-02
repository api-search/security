---
api_specs:
- filename: sportsbook-api-betting-analysis-api-openapi.yml
  format: yaml
  label: Sportsbook API Betting Analysis API
  slug: sportsbook-api-betting-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsbook-api/openapi/sportsbook-api-betting-analysis-api-openapi.yml
- filename: sportsbook-api-odds-api-openapi.yml
  format: yaml
  label: Sportsbook API Odds API
  slug: sportsbook-api-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsbook-api/openapi/sportsbook-api-odds-api-openapi.yml
- filename: sportsbook-api-reference-api-openapi.yml
  format: yaml
  label: Sportsbook API Reference API
  slug: sportsbook-api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsbook-api/openapi/sportsbook-api-reference-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: sportsbookapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 28 19:42:27 2027 GMT
  host: sportsbookapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 23:45:27 2027 GMT
  host: api.sportsbookapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sportsbook API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sportsbook API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Sportsbook API
provider_slug: sportsbook-api
slug: sportsbook-api-domain-security
source_filename: sportsbook-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sportsbookapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 19:42:27 2027 GMT\n  hsts: false\n- host: api.sportsbookapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:45:27 2027 GMT\n  hsts: false\ndomains:\n- domain: sportsbookapi.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sportsbook-api/security/sportsbook-api-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Sports Betting
- Odds
- Sports Data
- Gambling
---
