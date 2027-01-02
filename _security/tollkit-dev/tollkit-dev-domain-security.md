---
api_specs:
- filename: tollkit-dev-attestation-api-openapi.yml
  format: yaml
  label: Tollkit Attestation API
  slug: tollkit-dev-attestation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-attestation-api-openapi.yml
- filename: tollkit-dev-extraction-api-openapi.yml
  format: yaml
  label: Tollkit Extraction API
  slug: tollkit-dev-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-extraction-api-openapi.yml
- filename: tollkit-dev-finance-api-openapi.yml
  format: yaml
  label: Tollkit Finance API
  slug: tollkit-dev-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-finance-api-openapi.yml
- filename: tollkit-dev-maps-api-openapi.yml
  format: yaml
  label: Tollkit Maps API
  slug: tollkit-dev-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-maps-api-openapi.yml
- filename: tollkit-dev-market-data-api-openapi.yml
  format: yaml
  label: Tollkit Market data API
  slug: tollkit-dev-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-market-data-api-openapi.yml
- filename: tollkit-dev-meta-api-openapi.yml
  format: yaml
  label: Tollkit Meta API
  slug: tollkit-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-meta-api-openapi.yml
- filename: tollkit-dev-network-api-openapi.yml
  format: yaml
  label: Tollkit Network API
  slug: tollkit-dev-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-network-api-openapi.yml
- filename: tollkit-dev-public-data-api-openapi.yml
  format: yaml
  label: Tollkit Public data API
  slug: tollkit-dev-public-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-public-data-api-openapi.yml
- filename: tollkit-dev-text-api-openapi.yml
  format: yaml
  label: Tollkit Text API
  slug: tollkit-dev-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-text-api-openapi.yml
- filename: tollkit-dev-travel-api-openapi.yml
  format: yaml
  label: Tollkit Travel API
  slug: tollkit-dev-travel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-travel-api-openapi.yml
- filename: tollkit-dev-weather-api-openapi.yml
  format: yaml
  label: Tollkit Weather API
  slug: tollkit-dev-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-weather-api-openapi.yml
- filename: tollkit-dev-web-api-openapi.yml
  format: yaml
  label: Tollkit Web API
  slug: tollkit-dev-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-web-api-openapi.yml
- filename: tollkit-dev-weigh-station-api-openapi.yml
  format: yaml
  label: Tollkit Weigh Station API
  slug: tollkit-dev-weigh-station-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-weigh-station-api-openapi.yml
- filename: tollkit-dev-on-chain-api-openapi.yml
  format: yaml
  label: Tollkit On Chain API
  slug: tollkit-dev-on-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-on-chain-api-openapi.yml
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
  domain: tollkit.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  2 12:02:38 2027 GMT
  host: tollkit.dev
  hsts: false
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
- cert_expires: Feb 17 11:47:21 2027 GMT
  host: attest.tollkit.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 11:29:44 2027 GMT
  host: extract.tollkit.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tollkit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tollkit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tollkit
provider_slug: tollkit-dev
slug: tollkit-dev-domain-security
source_filename: tollkit-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tollkit.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 12:02:38 2027 GMT\n  hsts: false\n- host: attest.tollkit.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 11:47:21 2027 GMT\n  hsts: false\n- host: extract.tollkit.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 11:29:44 2027 GMT\n  hsts: false\ndomains:\n- domain: tollkit.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tollkit-dev/security/tollkit-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Cryptocurrency
- Wallets
- Automation
- Payments
---
