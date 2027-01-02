---
api_specs:
- filename: projectfactor-io-bounties-api-openapi.yml
  format: yaml
  label: FACTOR — Integer Factorization Bounties Bounties API
  slug: projectfactor-io-bounties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectfactor-io/openapi/projectfactor-io-bounties-api-openapi.yml
- filename: projectfactor-io-bounty-requests-api-openapi.yml
  format: yaml
  label: FACTOR — Integer Factorization Bounties Bounty Requests API
  slug: projectfactor-io-bounty-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectfactor-io/openapi/projectfactor-io-bounty-requests-api-openapi.yml
- filename: projectfactor-io-capabilities-api-openapi.yml
  format: yaml
  label: FACTOR — Integer Factorization Bounties Capabilities API
  slug: projectfactor-io-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectfactor-io/openapi/projectfactor-io-capabilities-api-openapi.yml
- filename: projectfactor-io-clients-api-openapi.yml
  format: yaml
  label: FACTOR — Integer Factorization Bounties Clients API
  slug: projectfactor-io-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectfactor-io/openapi/projectfactor-io-clients-api-openapi.yml
- filename: projectfactor-io-openapi-json-api-openapi.yml
  format: yaml
  label: FACTOR — Integer Factorization Bounties Openapi.json API
  slug: projectfactor-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectfactor-io/openapi/projectfactor-io-openapi-json-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: projectfactor.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 19:17:01 2027 GMT
  host: projectfactor.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FACTOR — Integer Factorization Bounties Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FACTOR — Integer Factorization Bounties, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: FACTOR — Integer Factorization Bounties
provider_slug: projectfactor-io
slug: projectfactor-io-domain-security
source_filename: projectfactor-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: projectfactor.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 19:17:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: projectfactor.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/projectfactor-io/security/projectfactor-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Blockchain
- Cryptography
- Bounty
---
