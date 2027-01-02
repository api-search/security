---
api_specs:
- filename: pred-authentication-api-openapi.yml
  format: yaml
  label: Pred Authentication API
  slug: pred-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pred/openapi/pred-authentication-api-openapi.yml
- filename: pred-market-discovery-api-openapi.yml
  format: yaml
  label: Pred Market Discovery API
  slug: pred-market-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pred/openapi/pred-market-discovery-api-openapi.yml
- filename: pred-orders-api-openapi.yml
  format: yaml
  label: Pred Orders API
  slug: pred-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pred/openapi/pred-orders-api-openapi.yml
- filename: pred-overview-api-openapi.yml
  format: yaml
  label: Pred Overview API
  slug: pred-overview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pred/openapi/pred-overview-api-openapi.yml
- filename: pred-portfolio-api-openapi.yml
  format: yaml
  label: Pred Portfolio API
  slug: pred-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pred/openapi/pred-portfolio-api-openapi.yml
- filename: pred-user-api-openapi.yml
  format: yaml
  label: Pred User API
  slug: pred-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pred/openapi/pred-user-api-openapi.yml
- filename: pred-websocket-api-openapi.yml
  format: yaml
  label: Pred WebSocket API
  slug: pred-websocket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pred/openapi/pred-websocket-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild ";"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pred.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gitbook.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 27 07:08:07 2027 GMT
  host: www.pred.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 23:38:38 2027 GMT
  host: pred-1.gitbook.io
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
- host: testnet.pred.app
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pred Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pred, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pred
provider_slug: pred
slug: pred-domain-security
source_filename: pred-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pred.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 07:08:07 2027 GMT\n  hsts: null\n- host: pred-1.gitbook.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:38:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: testnet.pred.app\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: pred.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \";\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: gitbook.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pred/security/pred-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Prediction Markets
- Sports
- Trading
- Exchange
- Web3
- Blockchain
- Base
- USDC
- Real-Time
---
