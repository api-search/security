---
api_specs:
- filename: bloq-auth-api-openapi.yml
  format: yaml
  label: Bloq Auth API
  slug: bloq-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloq/openapi/bloq-auth-api-openapi.yml
- filename: bloq-bloq-api-api-openapi.yml
  format: yaml
  label: Bloq Bloq API
  slug: bloq-bloq-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloq/openapi/bloq-bloq-api-api-openapi.yml
- filename: bloq-chains-api-openapi.yml
  format: yaml
  label: Bloq Chains API
  slug: bloq-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloq/openapi/bloq-chains-api-openapi.yml
- filename: bloq-logs-api-openapi.yml
  format: yaml
  label: Bloq Logs API
  slug: bloq-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloq/openapi/bloq-logs-api-openapi.yml
- filename: bloq-staking-api-openapi.yml
  format: yaml
  label: Bloq Staking API
  slug: bloq-staking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloq/openapi/bloq-staking-api-openapi.yml
- filename: bloq-status-api-openapi.yml
  format: yaml
  label: Bloq Status API
  slug: bloq-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloq/openapi/bloq-status-api-openapi.yml
- filename: bloq-users-api-openapi.yml
  format: yaml
  label: Bloq Users API
  slug: bloq-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloq/openapi/bloq-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bloq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
  - slack
hosts:
- cert_expires: Mar 10 07:26:47 2027 GMT
  host: bloq.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 02:04:58 2027 GMT
  host: docs.bloq.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: api.bloq.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bloq Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bloq, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bloq
provider_slug: bloq
slug: bloq-domain-security
source_filename: bloq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bloq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 07:26:47 2027 GMT\n  hsts: false\n- host: docs.bloq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 02:04:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.bloq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: bloq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bloq/security/bloq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Web3
- Infrastructure
- DeFi
- Blockchain
---
