---
api_specs:
- filename: gitcoin-bounties-api-openapi.yml
  format: yaml
  label: Gitcoin Bounties API
  slug: gitcoin-bounties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcoin/openapi/gitcoin-bounties-api-openapi.yml
- filename: gitcoin-contributors-api-openapi.yml
  format: yaml
  label: Gitcoin Contributors API
  slug: gitcoin-contributors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcoin/openapi/gitcoin-contributors-api-openapi.yml
- filename: gitcoin-grants-api-openapi.yml
  format: yaml
  label: Gitcoin Grants API
  slug: gitcoin-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcoin/openapi/gitcoin-grants-api-openapi.yml
- filename: gitcoin-model-analysis-api-openapi.yml
  format: yaml
  label: Gitcoin Model Analysis API
  slug: gitcoin-model-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcoin/openapi/gitcoin-model-analysis-api-openapi.yml
- filename: gitcoin-stamp-api-api-openapi.yml
  format: yaml
  label: Gitcoin Stamp API
  slug: gitcoin-stamp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcoin/openapi/gitcoin-stamp-api-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gitcoin.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 23:26:20 2027 GMT
  host: gitcoin.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: grants-stack-indexer-v2.gitcoin.co
  https: false
  https_record:
    present: false
- host: docs.gitcoin.co
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gitcoin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gitcoin, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gitcoin
provider_slug: gitcoin
slug: gitcoin-domain-security
source_filename: gitcoin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gitcoin.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 23:26:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: grants-stack-indexer-v2.gitcoin.co\n  https_record:\n    present: false\n  https: false\n- host: docs.gitcoin.co\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: gitcoin.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gitcoin/security/gitcoin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Public Goods
- Grants
- Bounties
- Quadratic Funding
- Web3
- Verifiable Credentials
- Identity
- Open Source
---
