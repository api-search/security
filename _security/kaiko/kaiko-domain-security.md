---
api_specs:
- filename: kaiko-canton-oracle-api-openapi.yml
  format: yaml
  label: Kaiko Canton Oracle API
  slug: kaiko-canton-oracle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiko/openapi/kaiko-canton-oracle-api-openapi.yml
- filename: kaiko-index-reference-data-api-openapi.yml
  format: yaml
  label: Kaiko Index Reference Data API
  slug: kaiko-index-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiko/openapi/kaiko-index-reference-data-api-openapi.yml
- filename: kaiko-indices-api-openapi.yml
  format: yaml
  label: Kaiko Indices API
  slug: kaiko-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiko/openapi/kaiko-indices-api-openapi.yml
- filename: kaiko-supply-api-openapi.yml
  format: yaml
  label: Kaiko Supply API
  slug: kaiko-supply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiko/openapi/kaiko-supply-api-openapi.yml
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
  domain: kaiko.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kaiko.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 31 08:58:39 2027 GMT
  host: www.kaiko.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 19:14:34 2027 GMT
  host: docs.kaiko.com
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
- cert_expires: Feb 17 02:37:44 2027 GMT
  host: us.market-api.kaiko.io
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kaiko Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kaiko, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kaiko
provider_slug: kaiko
slug: kaiko-domain-security
source_filename: kaiko-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kaiko.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 08:58:39 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: docs.kaiko.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 19:14:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: us.market-api.kaiko.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 02:37:44 2027 GMT\n  hsts: null\ndomains:\n- domain: kaiko.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: kaiko.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kaiko/security/kaiko-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Web3
- Cryptocurrency
- Market Data
- Institutional
- Foreign Exchange
- Indices
- Onchain
- Streaming
---
