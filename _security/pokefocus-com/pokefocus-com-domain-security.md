---
api_specs:
- filename: pokefocus-com-cards-api-openapi.yml
  format: yaml
  label: PokeFocus Cards API
  slug: pokefocus-com-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokefocus-com/openapi/pokefocus-com-cards-api-openapi.yml
- filename: pokefocus-com-market-pulse-api-openapi.yml
  format: yaml
  label: PokeFocus Market Pulse API
  slug: pokefocus-com-market-pulse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokefocus-com/openapi/pokefocus-com-market-pulse-api-openapi.yml
- filename: pokefocus-com-sealed-api-openapi.yml
  format: yaml
  label: PokeFocus Sealed API
  slug: pokefocus-com-sealed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokefocus-com/openapi/pokefocus-com-sealed-api-openapi.yml
- filename: pokefocus-com-sets-api-openapi.yml
  format: yaml
  label: PokeFocus Sets API
  slug: pokefocus-com-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokefocus-com/openapi/pokefocus-com-sets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pokefocus.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 04:01:05 2027 GMT
  host: pokefocus.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PokeFocus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PokeFocus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PokeFocus
provider_slug: pokefocus-com
slug: pokefocus-com-domain-security
source_filename: pokefocus-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pokefocus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:01:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pokefocus.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pokefocus-com/security/pokefocus-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Pokemon
- Cards
- Market Data
- Pricing
- Artificial Intelligence
---
