---
api_specs:
- filename: emerge-authentication-api-openapi.yml
  format: yaml
  label: Emerge Authentication API
  slug: emerge-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-authentication-api-openapi.yml
- filename: emerge-awards-api-openapi.yml
  format: yaml
  label: Emerge Awards API
  slug: emerge-awards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-awards-api-openapi.yml
- filename: emerge-network-partners-api-openapi.yml
  format: yaml
  label: Emerge Network Partners API
  slug: emerge-network-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-network-partners-api-openapi.yml
- filename: emerge-opportunities-api-openapi.yml
  format: yaml
  label: Emerge Opportunities API
  slug: emerge-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-opportunities-api-openapi.yml
- filename: emerge-options-api-openapi.yml
  format: yaml
  label: Emerge Options API
  slug: emerge-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-options-api-openapi.yml
- filename: emerge-shipments-api-openapi.yml
  format: yaml
  label: Emerge Shipments API
  slug: emerge-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-shipments-api-openapi.yml
- filename: emerge-tender-api-openapi.yml
  format: yaml
  label: Emerge Tender API
  slug: emerge-tender-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-tender-api-openapi.yml
- filename: emerge-tenders-api-openapi.yml
  format: yaml
  label: Emerge Tenders API
  slug: emerge-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-tenders-api-openapi.yml
- filename: emerge-webhooks-api-openapi.yml
  format: yaml
  label: Emerge Webhooks API
  slug: emerge-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: emergemarket.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sni.cloudflaressl.com"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: emergemarket.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 14 00:33:58 2027 GMT
  host: www.emergemarket.com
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
- cert_expires: Jan 27 23:54:42 2027 GMT
  host: api-docs.emergemarket.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 27 23:54:42 2027 GMT
  host: api.emergemarket.io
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
name: Emerge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Emerge, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Emerge
provider_slug: emerge
slug: emerge-domain-security
source_filename: emerge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.emergemarket.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 00:33:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs.emergemarket.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:54:42 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.emergemarket.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:54:42 2027 GMT\n  hsts: null\ndomains:\n- domain: emergemarket.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: emergemarket.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sni.cloudflaressl.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/emerge/security/emerge-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Freight
- Logistics
- Transportation
- Supply Chain
- Procurement
- Trucking
- Freight Marketplace
- Transportation Management
- Shipping
- Rate Benchmarking
- Webhook
- B2B Marketplace
---
