---
api_specs:
- filename: desenmascara-me-domain-check-api-openapi.yml
  format: yaml
  label: Desenmascara.me Domain Check API
  slug: desenmascara-me-domain-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desenmascara-me/openapi/desenmascara-me-domain-check-api-openapi.yml
- filename: desenmascara-me-fraud-feed-api-openapi.yml
  format: yaml
  label: Desenmascara.me Fraud Feed API
  slug: desenmascara-me-fraud-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desenmascara-me/openapi/desenmascara-me-fraud-feed-api-openapi.yml
- filename: desenmascara-me-public-api-openapi.yml
  format: yaml
  label: Desenmascara.me Public API
  slug: desenmascara-me-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desenmascara-me/openapi/desenmascara-me-public-api-openapi.yml
- filename: desenmascara-me-search-api-openapi.yml
  format: yaml
  label: Desenmascara.me Search API
  slug: desenmascara-me-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desenmascara-me/openapi/desenmascara-me-search-api-openapi.yml
- filename: desenmascara-me-threat-intel-api-openapi.yml
  format: yaml
  label: Desenmascara.me Threat Intel API
  slug: desenmascara-me-threat-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desenmascara-me/openapi/desenmascara-me-threat-intel-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: desenmascara.me
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 09:30:54 2027 GMT
  host: desenmascara.me
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Desenmascara.me Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Desenmascara.me, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Desenmascara.me
provider_slug: desenmascara-me
slug: desenmascara-me-domain-security
source_filename: desenmascara-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: desenmascara.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 09:30:54 2027 GMT\n  hsts: null\ndomains:\n- domain: desenmascara.me\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/desenmascara-me/security/desenmascara-me-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Fraud Prevention
- Scam Prevention
- Security
- Risk Intelligence
---
