---
api_specs:
- filename: swisswhaleintelligence-com-btc-api-openapi.yml
  format: yaml
  label: Swiss Whale Intelligence BTC API
  slug: swisswhaleintelligence-com-btc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisswhaleintelligence-com/openapi/swisswhaleintelligence-com-btc-api-openapi.yml
- filename: swisswhaleintelligence-com-cross-chain-api-openapi.yml
  format: yaml
  label: Swiss Whale Intelligence Cross Chain API
  slug: swisswhaleintelligence-com-cross-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisswhaleintelligence-com/openapi/swisswhaleintelligence-com-cross-chain-api-openapi.yml
- filename: swisswhaleintelligence-com-eth-api-openapi.yml
  format: yaml
  label: Swiss Whale Intelligence ETH API
  slug: swisswhaleintelligence-com-eth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisswhaleintelligence-com/openapi/swisswhaleintelligence-com-eth-api-openapi.yml
- filename: swisswhaleintelligence-com-gold-api-openapi.yml
  format: yaml
  label: Swiss Whale Intelligence Gold API
  slug: swisswhaleintelligence-com-gold-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisswhaleintelligence-com/openapi/swisswhaleintelligence-com-gold-api-openapi.yml
- filename: swisswhaleintelligence-com-meta-api-openapi.yml
  format: yaml
  label: Swiss Whale Intelligence Meta API
  slug: swisswhaleintelligence-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisswhaleintelligence-com/openapi/swisswhaleintelligence-com-meta-api-openapi.yml
- filename: swisswhaleintelligence-com-sol-api-openapi.yml
  format: yaml
  label: Swiss Whale Intelligence SOL API
  slug: swisswhaleintelligence-com-sol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisswhaleintelligence-com/openapi/swisswhaleintelligence-com-sol-api-openapi.yml
- filename: swisswhaleintelligence-com-usdt-api-openapi.yml
  format: yaml
  label: Swiss Whale Intelligence USDT API
  slug: swisswhaleintelligence-com-usdt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisswhaleintelligence-com/openapi/swisswhaleintelligence-com-usdt-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:avk359@gmail.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: swisswhaleintelligence.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 01:39:06 2027 GMT
  host: swisswhaleintelligence.com
  hsts: true
  hsts_max_age: 31536000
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
name: Swiss Whale Intelligence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Swiss Whale Intelligence, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Swiss Whale Intelligence
provider_slug: swisswhaleintelligence-com
slug: swisswhaleintelligence-com-domain-security
source_filename: swisswhaleintelligence-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: swisswhaleintelligence.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 01:39:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: swisswhaleintelligence.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:avk359@gmail.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swisswhaleintelligence-com/security/swisswhaleintelligence-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Analytics
- Onchain
- Dashboards
---
