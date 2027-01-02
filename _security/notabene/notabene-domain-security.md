---
api_specs:
- filename: overview
  format: yaml
  label: Notabene Node API (v2.1)
  slug: notabene-node-api-v21
  spec_type: Postman
  url: https://www.postman.com/notabene/notabene-public-travel-rule-apis/overview
- filename: notabene-address-ownership-api-openapi.yml
  format: yaml
  label: Notabene Address Ownership API
  slug: notabene-address-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-address-ownership-api-openapi.yml
- filename: notabene-audit-log-api-openapi.yml
  format: yaml
  label: Notabene Audit Log API
  slug: notabene-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-audit-log-api-openapi.yml
- filename: notabene-baselinesecurity-api-openapi.yml
  format: yaml
  label: Notabene Baseline Security API
  slug: notabene-baselinesecurity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-baselinesecurity-api-openapi.yml
- filename: notabene-entities-api-openapi.yml
  format: yaml
  label: Notabene Entities API
  slug: notabene-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-entities-api-openapi.yml
- filename: notabene-entity-api-openapi.yml
  format: yaml
  label: Notabene Entity API
  slug: notabene-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-entity-api-openapi.yml
- filename: notabene-members-api-openapi.yml
  format: yaml
  label: Notabene Members API
  slug: notabene-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-members-api-openapi.yml
- filename: notabene-network-api-openapi.yml
  format: yaml
  label: Notabene Network API
  slug: notabene-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-network-api-openapi.yml
- filename: notabene-pii-api-openapi.yml
  format: yaml
  label: Notabene PII API
  slug: notabene-pii-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-pii-api-openapi.yml
- filename: notabene-relationships-api-openapi.yml
  format: yaml
  label: Notabene Relationships API
  slug: notabene-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-relationships-api-openapi.yml
- filename: notabene-transfer-checks-api-openapi.yml
  format: yaml
  label: Notabene Transfer Checks API
  slug: notabene-transfer-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-transfer-checks-api-openapi.yml
- filename: notabene-transfer-operations-api-openapi.yml
  format: yaml
  label: Notabene Transfer Operations API
  slug: notabene-transfer-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-transfer-operations-api-openapi.yml
- filename: notabene-transfers-api-openapi.yml
  format: yaml
  label: Notabene Transfers API
  slug: notabene-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-transfers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: notabene.id
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Feb 25 17:55:08 2027 GMT
  host: notabene.id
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
name: Notabene Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Notabene, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Notabene
provider_slug: notabene
slug: notabene-domain-security
source_filename: notabene-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: notabene.id\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 17:55:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: notabene.id\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/notabene/security/notabene-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Crypto Compliance
- Travel Rule
- Stablecoin Payments
- Transaction Authorization
- Digital Assets
- Blockchain
- Regulations
---
