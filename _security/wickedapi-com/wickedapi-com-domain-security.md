---
api_specs:
- filename: wickedapi-com-ai-signals-api-openapi.yml
  format: yaml
  label: WickedAPI AI Signals API
  slug: wickedapi-com-ai-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-ai-signals-api-openapi.yml
- filename: wickedapi-com-crypto-news-api-openapi.yml
  format: yaml
  label: WickedAPI Crypto News API
  slug: wickedapi-com-crypto-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-crypto-news-api-openapi.yml
- filename: wickedapi-com-defi-macro-data-api-openapi.yml
  format: yaml
  label: WickedAPI DeFi & Macro Data API
  slug: wickedapi-com-defi-macro-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-defi-macro-data-api-openapi.yml
- filename: wickedapi-com-derivatives-flow-api-openapi.yml
  format: yaml
  label: WickedAPI Derivatives & Flow API
  slug: wickedapi-com-derivatives-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-derivatives-flow-api-openapi.yml
- filename: wickedapi-com-earnings-calendar-api-openapi.yml
  format: yaml
  label: WickedAPI Earnings Calendar API
  slug: wickedapi-com-earnings-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-earnings-calendar-api-openapi.yml
- filename: wickedapi-com-keys-api-openapi.yml
  format: yaml
  label: WickedAPI Keys API
  slug: wickedapi-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-keys-api-openapi.yml
- filename: wickedapi-com-liquidations-api-openapi.yml
  format: yaml
  label: WickedAPI Liquidations API
  slug: wickedapi-com-liquidations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-liquidations-api-openapi.yml
- filename: wickedapi-com-markets-macro-api-openapi.yml
  format: yaml
  label: WickedAPI Markets & Macro API
  slug: wickedapi-com-markets-macro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-markets-macro-api-openapi.yml
- filename: wickedapi-com-meta-api-openapi.yml
  format: yaml
  label: WickedAPI Meta API
  slug: wickedapi-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-meta-api-openapi.yml
- filename: wickedapi-com-on-chain-api-openapi.yml
  format: yaml
  label: WickedAPI On Chain API
  slug: wickedapi-com-on-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-on-chain-api-openapi.yml
- filename: wickedapi-com-polymarket-api-openapi.yml
  format: yaml
  label: WickedAPI Polymarket API
  slug: wickedapi-com-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-polymarket-api-openapi.yml
- filename: wickedapi-com-price-indicators-api-openapi.yml
  format: yaml
  label: WickedAPI Price & Indicators API
  slug: wickedapi-com-price-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-price-indicators-api-openapi.yml
- filename: wickedapi-com-verdict-api-openapi.yml
  format: yaml
  label: WickedAPI Verdict API
  slug: wickedapi-com-verdict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-verdict-api-openapi.yml
- filename: wickedapi-com-wallet-portfolio-api-openapi.yml
  format: yaml
  label: WickedAPI Wallet Portfolio API
  slug: wickedapi-com-wallet-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-wallet-portfolio-api-openapi.yml
- filename: wickedapi-com-web-search-api-openapi.yml
  format: yaml
  label: WickedAPI Web Search API
  slug: wickedapi-com-web-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-web-search-api-openapi.yml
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
  domain: wickedapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 23:28:31 2027 GMT
  host: wickedapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 04:48:31 2027 GMT
  host: api.wickedapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: WickedAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WickedAPI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: WickedAPI
provider_slug: wickedapi-com
slug: wickedapi-com-domain-security
source_filename: wickedapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wickedapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:28:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.wickedapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 04:48:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wickedapi.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wickedapi-com/security/wickedapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Autonomous Agents
- Market Data
- Token Safety
- Identity Verification
- Reputation
---
