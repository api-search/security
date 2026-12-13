---
api_specs:
- filename: ally-invest-accounts-api-openapi.yml
  format: yaml
  label: Ally Invest Accounts API
  slug: ally-invest-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ally-financial/openapi/ally-invest-accounts-api-openapi.yml
- filename: ally-invest-market-data-api-openapi.yml
  format: yaml
  label: Ally Invest Market Data API
  slug: ally-invest-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ally-financial/openapi/ally-invest-market-data-api-openapi.yml
- filename: ally-invest-member-api-openapi.yml
  format: yaml
  label: Ally Invest Member API
  slug: ally-invest-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ally-financial/openapi/ally-invest-member-api-openapi.yml
- filename: ally-invest-orders-api-openapi.yml
  format: yaml
  label: Ally Invest Orders API
  slug: ally-invest-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ally-financial/openapi/ally-invest-orders-api-openapi.yml
- filename: ally-invest-utilities-api-openapi.yml
  format: yaml
  label: Ally Invest Utilities API
  slug: ally-invest-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ally-financial/openapi/ally-invest-utilities-api-openapi.yml
- filename: ally-invest-watchlists-api-openapi.yml
  format: yaml
  label: Ally Invest Watchlists API
  slug: ally-invest-watchlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ally-financial/openapi/ally-invest-watchlists-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: ally.com
  spf: true
hosts:
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: www.ally.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- host: devapi.invest.ally.com
  https: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ally Financial Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ally Financial, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Ally Financial
provider_slug: ally-financial
slug: ally-financial-domain-security
source_filename: ally-financial-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ally.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: null\n- host: devapi.invest.ally.com\n  https: false\ndomains:\n- domain: ally.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ally-financial/security/ally-financial-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Banking
- Auto Finance
- Investing
- Lending
- Open Finance
- United States
- Super-Regional Bank
- Fortune 500
- Consumer Banking
- Brokerage
- Trading
- Finance
- Stocks
- Options
- Market Data
- Self-Directed
- Financial Services
---
