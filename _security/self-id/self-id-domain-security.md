---
api_specs:
- filename: self-id-commits-api-openapi.yml
  format: yaml
  label: Self.ID Commits API
  slug: self-id-commits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/self-id/openapi/self-id-commits-api-openapi.yml
- filename: self-id-multiqueries-api-openapi.yml
  format: yaml
  label: Self.ID Multiqueries API
  slug: self-id-multiqueries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/self-id/openapi/self-id-multiqueries-api-openapi.yml
- filename: self-id-node-api-openapi.yml
  format: yaml
  label: Self.ID Node API
  slug: self-id-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/self-id/openapi/self-id-node-api-openapi.yml
- filename: self-id-pins-api-openapi.yml
  format: yaml
  label: Self.ID Pins API
  slug: self-id-pins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/self-id/openapi/self-id-pins-api-openapi.yml
- filename: self-id-streams-api-openapi.yml
  format: yaml
  label: Self.ID Streams API
  slug: self-id-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/self-id/openapi/self-id-streams-api-openapi.yml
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
  domain: ceramic.network
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: 3boxlabs.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 13 02:00:45 2027 GMT
  host: developers.ceramic.network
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
- host: ceramic-clay.3boxlabs.com
  https: false
  https_record:
    present: false
- host: gateway.ceramic.network
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Self.ID Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Self.ID, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Self.ID
provider_slug: self-id
slug: self-id-domain-security
source_filename: self-id-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developers.ceramic.network\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 02:00:45 2027 GMT\n  hsts: false\n- host: ceramic-clay.3boxlabs.com\n  https_record:\n    present: false\n  https: false\n- host: gateway.ceramic.network\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ceramic.network\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: 3boxlabs.com\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/self-id/security/self-id-domain-security.yml
summary_line: TLSv1.3
tags:
- Decentralized Identity
- DID
- Ceramic
- Self-Sovereign Identity
- Web3
- Verifiable Credentials
- Blockchain
---
