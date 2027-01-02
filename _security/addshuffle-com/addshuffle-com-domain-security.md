---
api_specs:
- filename: addshuffle-com-credits-api-openapi.yml
  format: yaml
  label: Shuffle Credits API
  slug: addshuffle-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addshuffle-com/openapi/addshuffle-com-credits-api-openapi.yml
- filename: addshuffle-com-l402-api-openapi.yml
  format: yaml
  label: Shuffle L402 API
  slug: addshuffle-com-l402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addshuffle-com/openapi/addshuffle-com-l402-api-openapi.yml
- filename: addshuffle-com-manual-mode-api-openapi.yml
  format: yaml
  label: Shuffle Manual Mode API
  slug: addshuffle-com-manual-mode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addshuffle-com/openapi/addshuffle-com-manual-mode-api-openapi.yml
- filename: addshuffle-com-utilities-api-openapi.yml
  format: yaml
  label: Shuffle Utilities API
  slug: addshuffle-com-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addshuffle-com/openapi/addshuffle-com-utilities-api-openapi.yml
- filename: addshuffle-com-video-chain-api-openapi.yml
  format: yaml
  label: Shuffle Video Chain API
  slug: addshuffle-com-video-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addshuffle-com/openapi/addshuffle-com-video-chain-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: textshuffle.com
  spf: true
hosts:
- cert_expires: Jan 30 19:45:25 2027 GMT
  host: www.textshuffle.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Shuffle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shuffle, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Shuffle
provider_slug: addshuffle-com
slug: addshuffle-com-domain-security
source_filename: addshuffle-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.textshuffle.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 19:45:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: textshuffle.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/addshuffle-com/security/addshuffle-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Social Media
- Automation
- Marketing
- Software-as-a-Service
---
