---
api_specs:
- filename: stablesea-liquidity-providers-api-openapi.yml
  format: yaml
  label: Stablesea Liquidity Providers API
  slug: stablesea-liquidity-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stablesea/openapi/stablesea-liquidity-providers-api-openapi.yml
- filename: stablesea-organizations-api-openapi.yml
  format: yaml
  label: Stablesea Organizations API
  slug: stablesea-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stablesea/openapi/stablesea-organizations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: stablesea.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - google
  - notion
hosts:
- cert_expires: Mar  8 22:46:54 2027 GMT
  host: www.stablesea.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: api-sandbox.stablesea.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Stablesea Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stablesea, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Stablesea
provider_slug: stablesea
slug: stablesea-domain-security
source_filename: stablesea-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.stablesea.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 22:46:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-sandbox.stablesea.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: stablesea.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stablesea/security/stablesea-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Stablecoins
- Payments
- Cash Management
- Treasury
- Cross-Border Payments
- Liquidity
- Fintech
- On-Off Ramp
- Cryptocurrency
---
