---
api_specs:
- filename: trdefi-com-badges-api-openapi.yml
  format: yaml
  label: TRDEFI Badges API
  slug: trdefi-com-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trdefi-com/openapi/trdefi-com-badges-api-openapi.yml
- filename: trdefi-com-catalogue-api-openapi.yml
  format: yaml
  label: TRDEFI Catalogue API
  slug: trdefi-com-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trdefi-com/openapi/trdefi-com-catalogue-api-openapi.yml
- filename: trdefi-com-demo-api-openapi.yml
  format: yaml
  label: TRDEFI Demo API
  slug: trdefi-com-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trdefi-com/openapi/trdefi-com-demo-api-openapi.yml
- filename: trdefi-com-fusion-api-openapi.yml
  format: yaml
  label: TRDEFI Fusion API
  slug: trdefi-com-fusion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trdefi-com/openapi/trdefi-com-fusion-api-openapi.yml
- filename: trdefi-com-positions-api-openapi.yml
  format: yaml
  label: TRDEFI Positions API
  slug: trdefi-com-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trdefi-com/openapi/trdefi-com-positions-api-openapi.yml
- filename: trdefi-com-quotes-api-openapi.yml
  format: yaml
  label: TRDEFI Quotes API
  slug: trdefi-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trdefi-com/openapi/trdefi-com-quotes-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: true
  domain: trdefi.com
  spf: true
hosts:
- cert_expires: Jan 27 13:39:49 2027 GMT
  host: trdefi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TRDEFI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TRDEFI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: TRDEFI
provider_slug: trdefi-com
slug: trdefi-com-domain-security
source_filename: trdefi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trdefi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 13:39:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: trdefi.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trdefi-com/security/trdefi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Non-Custodial Wallet
- Multi-Chain
---
