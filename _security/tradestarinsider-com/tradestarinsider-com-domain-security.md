---
api_specs:
- filename: tradestarinsider-com-activist-api-openapi.yml
  format: yaml
  label: TradeStar Insider Activist API
  slug: tradestarinsider-com-activist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-activist-api-openapi.yml
- filename: tradestarinsider-com-amendments-api-openapi.yml
  format: yaml
  label: TradeStar Insider Amendments API
  slug: tradestarinsider-com-amendments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-amendments-api-openapi.yml
- filename: tradestarinsider-com-fund-api-openapi.yml
  format: yaml
  label: TradeStar Insider Fund API
  slug: tradestarinsider-com-fund-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-fund-api-openapi.yml
- filename: tradestarinsider-com-health-api-openapi.yml
  format: yaml
  label: TradeStar Insider Health API
  slug: tradestarinsider-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-health-api-openapi.yml
- filename: tradestarinsider-com-public-api-openapi.yml
  format: yaml
  label: TradeStar Insider Public API
  slug: tradestarinsider-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-public-api-openapi.yml
- filename: tradestarinsider-com-signals-api-openapi.yml
  format: yaml
  label: TradeStar Insider Signals API
  slug: tradestarinsider-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-signals-api-openapi.yml
- filename: tradestarinsider-com-usaspending-api-openapi.yml
  format: yaml
  label: TradeStar Insider Usaspending API
  slug: tradestarinsider-com-usaspending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-usaspending-api-openapi.yml
- filename: tradestarinsider-com-verify-api-openapi.yml
  format: yaml
  label: TradeStar Insider Verify API
  slug: tradestarinsider-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-verify-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tradestarinsider.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 12:07:51 2027 GMT
  host: tradestarinsider.com
  hsts: false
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
- cert_expires: Feb  3 12:07:51 2027 GMT
  host: www.tradestarinsider.com
  hsts: null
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
- cert_expires: Feb  3 12:07:51 2027 GMT
  host: api.tradestarinsider.com
  hsts: false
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TradeStar Insider Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TradeStar Insider, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TradeStar Insider
provider_slug: tradestarinsider-com
slug: tradestarinsider-com-domain-security
source_filename: tradestarinsider-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tradestarinsider.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 12:07:51 2027 GMT\n  hsts: false\n- host: www.tradestarinsider.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 12:07:51 2027 GMT\n  hsts: null\n- host: api.tradestarinsider.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 12:07:51 2027 GMT\n  hsts: false\ndomains:\n- domain: tradestarinsider.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tradestarinsider-com/security/tradestarinsider-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Data
- SEC
- Insider Trading
---
