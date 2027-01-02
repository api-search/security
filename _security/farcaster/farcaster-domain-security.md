---
api_specs:
- filename: farcaster-casts-api-openapi.yml
  format: yaml
  label: Farcaster Casts API
  slug: farcaster-casts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-casts-api-openapi.yml
- filename: farcaster-events-api-openapi.yml
  format: yaml
  label: Farcaster Events API
  slug: farcaster-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-events-api-openapi.yml
- filename: farcaster-info-api-openapi.yml
  format: yaml
  label: Farcaster Info API
  slug: farcaster-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-info-api-openapi.yml
- filename: farcaster-links-api-openapi.yml
  format: yaml
  label: Farcaster Links API
  slug: farcaster-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-links-api-openapi.yml
- filename: farcaster-reactions-api-openapi.yml
  format: yaml
  label: Farcaster Reactions API
  slug: farcaster-reactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-reactions-api-openapi.yml
- filename: farcaster-submit-api-openapi.yml
  format: yaml
  label: Farcaster Submit API
  slug: farcaster-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-submit-api-openapi.yml
- filename: farcaster-verifications-api-openapi.yml
  format: yaml
  label: Farcaster Verifications API
  slug: farcaster-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-verifications-api-openapi.yml
- filename: farcaster-on-chain-api-openapi.yml
  format: yaml
  label: Farcaster On Chain API
  slug: farcaster-on-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-on-chain-api-openapi.yml
- filename: farcaster-user-data-api-openapi.yml
  format: yaml
  label: Farcaster User Data API
  slug: farcaster-user-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-user-data-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: farcaster.xyz
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Dec 30 10:45:43 2026 GMT
  host: www.farcaster.xyz
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Jan 19 13:44:15 2027 GMT
  host: snapchain.farcaster.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 06:20:38 2027 GMT
  host: miniapps.farcaster.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Farcaster Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Farcaster, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Farcaster
provider_slug: farcaster
slug: farcaster-domain-security
source_filename: farcaster-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.farcaster.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 10:45:43 2026 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: snapchain.farcaster.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 13:44:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: miniapps.farcaster.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 06:20:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: farcaster.xyz\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\
  \n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/farcaster/security/farcaster-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Farcaster
- Social
- Decentralized
- Protocol
- Mini Apps
- Frames
- Authentication
- Web3
- SDK
---
