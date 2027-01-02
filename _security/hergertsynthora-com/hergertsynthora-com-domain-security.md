---
api_specs:
- filename: hergertsynthora-com-discovery-api-openapi.yml
  format: yaml
  label: Hergert Synthora Discovery API
  slug: hergertsynthora-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hergertsynthora-com/openapi/hergertsynthora-com-discovery-api-openapi.yml
- filename: hergertsynthora-com-polymarket-api-openapi.yml
  format: yaml
  label: Hergert Synthora Polymarket API
  slug: hergertsynthora-com-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hergertsynthora-com/openapi/hergertsynthora-com-polymarket-api-openapi.yml
- filename: hergertsynthora-com-safety-api-openapi.yml
  format: yaml
  label: Hergert Synthora Safety API
  slug: hergertsynthora-com-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hergertsynthora-com/openapi/hergertsynthora-com-safety-api-openapi.yml
- filename: hergertsynthora-com-wallet-enrichment-api-openapi.yml
  format: yaml
  label: Hergert Synthora Wallet Enrichment API
  slug: hergertsynthora-com-wallet-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hergertsynthora-com/openapi/hergertsynthora-com-wallet-enrichment-api-openapi.yml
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
  domain: hergertsynthora.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 13:19:31 2027 GMT
  host: hergertsynthora.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  8 23:59:59 2027 GMT
  host: mundo.hergertsynthora.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  8 23:59:59 2027 GMT
  host: pay.hergertsynthora.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hergert Synthora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hergert Synthora, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hergert Synthora
provider_slug: hergertsynthora-com
slug: hergertsynthora-com-domain-security
source_filename: hergertsynthora-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hergertsynthora.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 13:19:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mundo.hergertsynthora.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 23:59:59 2027 GMT\n  hsts: false\n- host: pay.hergertsynthora.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: hergertsynthora.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hergertsynthora-com/security/hergertsynthora-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Agents
- A2A
- MCP
- x402
- Web3
- Sanctions Screening
- Prediction Markets
- OSINT
- Blockchain
- Spain
---
