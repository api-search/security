---
api_specs:
- filename: tickerfacts-com-companies-api-openapi.yml
  format: yaml
  label: TickerFacts Companies API
  slug: tickerfacts-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-companies-api-openapi.yml
- filename: tickerfacts-com-counties-api-openapi.yml
  format: yaml
  label: TickerFacts Counties API
  slug: tickerfacts-com-counties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-counties-api-openapi.yml
- filename: tickerfacts-com-economy-api-openapi.yml
  format: yaml
  label: TickerFacts Economy API
  slug: tickerfacts-com-economy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-economy-api-openapi.yml
- filename: tickerfacts-com-evidence-api-openapi.yml
  format: yaml
  label: TickerFacts Evidence API
  slug: tickerfacts-com-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-evidence-api-openapi.yml
- filename: tickerfacts-com-feedback-api-openapi.yml
  format: yaml
  label: TickerFacts Feedback API
  slug: tickerfacts-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-feedback-api-openapi.yml
- filename: tickerfacts-com-keys-api-openapi.yml
  format: yaml
  label: TickerFacts Keys API
  slug: tickerfacts-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-keys-api-openapi.yml
- filename: tickerfacts-com-refresh-api-openapi.yml
  format: yaml
  label: TickerFacts Refresh API
  slug: tickerfacts-com-refresh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-refresh-api-openapi.yml
- filename: tickerfacts-com-research-api-openapi.yml
  format: yaml
  label: TickerFacts Research API
  slug: tickerfacts-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-research-api-openapi.yml
- filename: tickerfacts-com-screen-api-openapi.yml
  format: yaml
  label: TickerFacts Screen API
  slug: tickerfacts-com-screen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-screen-api-openapi.yml
- filename: tickerfacts-com-search-api-openapi.yml
  format: yaml
  label: TickerFacts Search API
  slug: tickerfacts-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-search-api-openapi.yml
- filename: tickerfacts-com-valuation-api-openapi.yml
  format: yaml
  label: TickerFacts Valuation API
  slug: tickerfacts-com-valuation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-valuation-api-openapi.yml
- filename: tickerfacts-com-watchlist-api-openapi.yml
  format: yaml
  label: TickerFacts Watchlist API
  slug: tickerfacts-com-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-watchlist-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tickerfacts.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 15 07:43:25 2027 GMT
  host: tickerfacts.com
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
name: TickerFacts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TickerFacts, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: TickerFacts
provider_slug: tickerfacts-com
slug: tickerfacts-com-domain-security
source_filename: tickerfacts-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tickerfacts.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 07:43:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tickerfacts.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tickerfacts-com/security/tickerfacts-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Finance
- SEC
- Fundamentals
- Data
- Company
---
