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
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: true
  domain: farcaster.xyz
  spf: true
hosts:
- cert_expires: Dec 20 10:21:11 2026 GMT
  host: www.farcaster.xyz
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 19 13:44:15 2027 GMT
  host: snapchain.farcaster.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  4 06:20:38 2027 GMT
  host: miniapps.farcaster.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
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
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.farcaster.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 20 10:21:11 2026 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: snapchain.farcaster.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 13:44:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: miniapps.farcaster.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 06:20:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: farcaster.xyz\n  dnssec: true\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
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
