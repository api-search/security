---
api_specs:
- filename: m0-order-api-openapi.yml
  format: yaml
  label: M0 Order API
  slug: m0-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m0/openapi/m0-order-api-openapi.yml
- filename: m0-permit-api-openapi.yml
  format: yaml
  label: M0 Permit API
  slug: m0-permit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m0/openapi/m0-permit-api-openapi.yml
- filename: m0-quote-api-openapi.yml
  format: yaml
  label: M0 Quote API
  slug: m0-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m0/openapi/m0-quote-api-openapi.yml
- filename: m0-topology-api-openapi.yml
  format: yaml
  label: M0 Topology API
  slug: m0-topology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m0/openapi/m0-topology-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: m0.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 00:33:41 2027 GMT
  host: m0.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 07:31:51 2027 GMT
  host: docs.m0.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 02:47:59 2027 GMT
  host: protocol-api.m0.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: M0 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for M0, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: M0
provider_slug: m0
slug: m0-domain-security
source_filename: m0-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: m0.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 00:33:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.m0.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 07:31:51 2027 GMT\n  hsts: false\n- host: protocol-api.m0.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 02:47:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: m0.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/m0/security/m0-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Stablecoins
- Payments
- Blockchain
- DeFi
- Cross-Chain
- Infrastructure
- Stablecoin Issuance
---
