---
api_specs:
- filename: keygarden-io-mcp-api-openapi.yml
  format: yaml
  label: KeyGarden MCP API
  slug: keygarden-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-mcp-api-openapi.yml
- filename: keygarden-io-packs-api-openapi.yml
  format: yaml
  label: KeyGarden Packs API
  slug: keygarden-io-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-packs-api-openapi.yml
- filename: keygarden-io-public-api-openapi.yml
  format: yaml
  label: KeyGarden Public API
  slug: keygarden-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-public-api-openapi.yml
- filename: keygarden-io-push-api-openapi.yml
  format: yaml
  label: KeyGarden Push API
  slug: keygarden-io-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-push-api-openapi.yml
- filename: keygarden-io-qr-push-api-openapi.yml
  format: yaml
  label: KeyGarden Qr Push API
  slug: keygarden-io-qr-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-qr-push-api-openapi.yml
- filename: keygarden-io-stamp-api-openapi.yml
  format: yaml
  label: KeyGarden Stamp API
  slug: keygarden-io-stamp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-stamp-api-openapi.yml
- filename: keygarden-io-usage-api-openapi.yml
  format: yaml
  label: KeyGarden Usage API
  slug: keygarden-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-usage-api-openapi.yml
- filename: keygarden-io-verify-api-openapi.yml
  format: yaml
  label: KeyGarden Verify API
  slug: keygarden-io-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-verify-api-openapi.yml
- filename: keygarden-io-well-known-api-openapi.yml
  format: yaml
  label: KeyGarden .well Known API
  slug: keygarden-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: keygarden.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 16:22:07 2027 GMT
  host: keygarden.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: KeyGarden Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KeyGarden, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: KeyGarden
provider_slug: keygarden-io
slug: keygarden-io-domain-security
source_filename: keygarden-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: keygarden.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 16:22:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: keygarden.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/keygarden-io/security/keygarden-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Proof-of-Record
- Stamping
- Supply-Chain
- API
---
