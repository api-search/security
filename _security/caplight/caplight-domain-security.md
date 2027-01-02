---
api_specs:
- filename: caplight-companies-api-openapi.yml
  format: yaml
  label: Caplight Companies API
  slug: caplight-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight/openapi/caplight-companies-api-openapi.yml
- filename: caplight-company-api-openapi.yml
  format: yaml
  label: Caplight Company API
  slug: caplight-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight/openapi/caplight-company-api-openapi.yml
- filename: caplight-company-details-api-openapi.yml
  format: yaml
  label: Caplight Company Details API
  slug: caplight-company-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight/openapi/caplight-company-details-api-openapi.yml
- filename: caplight-company-filings-api-openapi.yml
  format: yaml
  label: Caplight Company Filings API
  slug: caplight-company-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight/openapi/caplight-company-filings-api-openapi.yml
- filename: caplight-company-lookup-api-openapi.yml
  format: yaml
  label: Caplight Company Lookup API
  slug: caplight-company-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight/openapi/caplight-company-lookup-api-openapi.yml
- filename: caplight-composite-index-api-openapi.yml
  format: yaml
  label: Caplight Composite Index API
  slug: caplight-composite-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight/openapi/caplight-composite-index-api-openapi.yml
- filename: caplight-comps-api-openapi.yml
  format: yaml
  label: Caplight Comps API
  slug: caplight-comps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight/openapi/caplight-comps-api-openapi.yml
- filename: caplight-fund-marks-api-openapi.yml
  format: yaml
  label: Caplight Fund Marks API
  slug: caplight-fund-marks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight/openapi/caplight-fund-marks-api-openapi.yml
- filename: caplight-funding-rounds-api-openapi.yml
  format: yaml
  label: Caplight Funding Rounds API
  slug: caplight-funding-rounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight/openapi/caplight-funding-rounds-api-openapi.yml
- filename: caplight-investors-api-openapi.yml
  format: yaml
  label: Caplight Investors API
  slug: caplight-investors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight/openapi/caplight-investors-api-openapi.yml
- filename: caplight-live-orderbook-api-openapi.yml
  format: yaml
  label: Caplight Live Orderbook API
  slug: caplight-live-orderbook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight/openapi/caplight-live-orderbook-api-openapi.yml
- filename: caplight-news-api-openapi.yml
  format: yaml
  label: Caplight News API
  slug: caplight-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight/openapi/caplight-news-api-openapi.yml
- filename: caplight-order-history-api-openapi.yml
  format: yaml
  label: Caplight Order History API
  slug: caplight-order-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight/openapi/caplight-order-history-api-openapi.yml
- filename: caplight-stock-splits-api-openapi.yml
  format: yaml
  label: Caplight Stock Splits API
  slug: caplight-stock-splits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight/openapi/caplight-stock-splits-api-openapi.yml
- filename: caplight-trade-history-api-openapi.yml
  format: yaml
  label: Caplight Trade History API
  slug: caplight-trade-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight/openapi/caplight-trade-history-api-openapi.yml
- filename: caplight-market-price-api-openapi.yml
  format: yaml
  label: Caplight Market Price API
  slug: caplight-market-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight/openapi/caplight-market-price-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "ssl.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: caplight.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cloudfunctions.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 05:18:27 2027 GMT
  host: www.caplight.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 00:32:45 2027 GMT
  host: platform.caplight.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:34:45 2027 GMT
  host: us-central1-caplight-prod.cloudfunctions.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Caplight Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Caplight, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Caplight
provider_slug: caplight
slug: caplight-domain-security
source_filename: caplight-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.caplight.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 05:18:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: platform.caplight.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 00:32:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: us-central1-caplight-prod.cloudfunctions.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:34:45 2027 GMT\n  hsts: null\ndomains:\n- domain: caplight.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cloudfunctions.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/caplight/security/caplight-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Private Markets
- Secondary Market
- Market Data
- Venture Capital
- Company Data
- Investor Data
- Funding Rounds
- Pricing Data
- Financial Data
- Fintech
- MCP
- Agent-Native
---
