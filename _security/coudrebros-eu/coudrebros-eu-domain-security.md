---
api_specs:
- filename: coudrebros-eu-auth-api-openapi.yml
  format: yaml
  label: Coudre Bros. Auth API
  slug: coudrebros-eu-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coudrebros-eu/openapi/coudrebros-eu-auth-api-openapi.yml
- filename: coudrebros-eu-health-api-openapi.yml
  format: yaml
  label: Coudre Bros. Health API
  slug: coudrebros-eu-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coudrebros-eu/openapi/coudrebros-eu-health-api-openapi.yml
- filename: coudrebros-eu-mint-api-openapi.yml
  format: yaml
  label: Coudre Bros. Mint API
  slug: coudrebros-eu-mint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coudrebros-eu/openapi/coudrebros-eu-mint-api-openapi.yml
- filename: coudrebros-eu-notary-api-openapi.yml
  format: yaml
  label: Coudre Bros. Notary API
  slug: coudrebros-eu-notary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coudrebros-eu/openapi/coudrebros-eu-notary-api-openapi.yml
- filename: coudrebros-eu-payment-api-openapi.yml
  format: yaml
  label: Coudre Bros. Payment API
  slug: coudrebros-eu-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coudrebros-eu/openapi/coudrebros-eu-payment-api-openapi.yml
- filename: coudrebros-eu-prerequisites-api-openapi.yml
  format: yaml
  label: Coudre Bros. Prerequisites API
  slug: coudrebros-eu-prerequisites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coudrebros-eu/openapi/coudrebros-eu-prerequisites-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: coudrebros.eu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 24 18:30:09 2027 GMT
  host: www.coudrebros.eu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 17:25:23 2027 GMT
  host: nftapi.coudrebros.eu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 12:59:35 2027 GMT
  host: testnet.nftapi.coudrebros.eu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Coudre Bros. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coudre Bros., probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Coudre Bros.
provider_slug: coudrebros-eu
slug: coudrebros-eu-domain-security
source_filename: coudrebros-eu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.coudrebros.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 18:30:09 2027 GMT\n  hsts: false\n- host: nftapi.coudrebros.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 17:25:23 2027 GMT\n  hsts: null\n- host: testnet.nftapi.coudrebros.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 12:59:35 2027 GMT\n  hsts: null\ndomains:\n- domain: coudrebros.eu\n  dnssec: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coudrebros-eu/security/coudrebros-eu-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Cardano
- Blockchain
- Stake Pool
- NFT
- Minting
- Notary
- AI Agents
- MCP
- Web3
---
