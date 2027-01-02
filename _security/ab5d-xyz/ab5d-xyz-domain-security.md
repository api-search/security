---
api_specs:
- filename: ab5d-xyz-artist-tdh-api-openapi.yml
  format: yaml
  label: AB5D Artist Tdh API
  slug: ab5d-xyz-artist-tdh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ab5d-xyz/openapi/ab5d-xyz-artist-tdh-api-openapi.yml
- filename: ab5d-xyz-artists-api-openapi.yml
  format: yaml
  label: AB5D Artists API
  slug: ab5d-xyz-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ab5d-xyz/openapi/ab5d-xyz-artists-api-openapi.yml
- filename: ab5d-xyz-bounties-api-openapi.yml
  format: yaml
  label: AB5D Bounties API
  slug: ab5d-xyz-bounties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ab5d-xyz/openapi/ab5d-xyz-bounties-api-openapi.yml
- filename: ab5d-xyz-eligibility-api-openapi.yml
  format: yaml
  label: AB5D Eligibility API
  slug: ab5d-xyz-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ab5d-xyz/openapi/ab5d-xyz-eligibility-api-openapi.yml
- filename: ab5d-xyz-holdings-api-openapi.yml
  format: yaml
  label: AB5D Holdings API
  slug: ab5d-xyz-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ab5d-xyz/openapi/ab5d-xyz-holdings-api-openapi.yml
- filename: ab5d-xyz-otdh-api-openapi.yml
  format: yaml
  label: AB5D Otdh API
  slug: ab5d-xyz-otdh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ab5d-xyz/openapi/ab5d-xyz-otdh-api-openapi.yml
- filename: ab5d-xyz-receipts-json-api-openapi.yml
  format: yaml
  label: AB5D Receipts.json API
  slug: ab5d-xyz-receipts-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ab5d-xyz/openapi/ab5d-xyz-receipts-json-api-openapi.yml
- filename: ab5d-xyz-reputation-api-openapi.yml
  format: yaml
  label: AB5D Reputation API
  slug: ab5d-xyz-reputation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ab5d-xyz/openapi/ab5d-xyz-reputation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ab5d.xyz
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  6 02:41:11 2027 GMT
  host: ab5d.xyz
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AB5D Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AB5D, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: AB5D
provider_slug: ab5d-xyz
slug: ab5d-xyz-domain-security
source_filename: ab5d-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ab5d.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 02:41:11 2027 GMT\n  hsts: false\ndomains:\n- domain: ab5d.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ab5d-xyz/security/ab5d-xyz-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Art
- Blockchain
- Generative Art
- Archives
- NFT
---
