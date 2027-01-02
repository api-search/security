---
api_specs:
- filename: forex-com-account-api-openapi.yml
  format: yaml
  label: FOREX.com Account API
  slug: forex-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forex-com/openapi/forex-com-account-api-openapi.yml
- filename: forex-com-margin-api-openapi.yml
  format: yaml
  label: FOREX.com Margin API
  slug: forex-com-margin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forex-com/openapi/forex-com-margin-api-openapi.yml
- filename: forex-com-market-api-openapi.yml
  format: yaml
  label: FOREX.com Market API
  slug: forex-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forex-com/openapi/forex-com-market-api-openapi.yml
- filename: forex-com-orders-api-openapi.yml
  format: yaml
  label: FOREX.com Orders API
  slug: forex-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forex-com/openapi/forex-com-orders-api-openapi.yml
- filename: forex-com-positions-api-openapi.yml
  format: yaml
  label: FOREX.com Positions API
  slug: forex-com-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forex-com/openapi/forex-com-positions-api-openapi.yml
- filename: forex-com-pricing-api-openapi.yml
  format: yaml
  label: FOREX.com Pricing API
  slug: forex-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forex-com/openapi/forex-com-pricing-api-openapi.yml
- filename: forex-com-session-api-openapi.yml
  format: yaml
  label: FOREX.com Session API
  slug: forex-com-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forex-com/openapi/forex-com-session-api-openapi.yml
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
  domain: forex.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cityindex.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  7 20:26:41 2027 GMT
  host: www.forex.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 02:09:09 2027 GMT
  host: ciapi.cityindex.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FOREX.com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FOREX.com, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FOREX.com
provider_slug: forex-com
slug: forex-com-domain-security
source_filename: forex-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.forex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 20:26:41 2027 GMT\n  hsts: null\n- host: ciapi.cityindex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 02:09:09 2027 GMT\n  hsts: null\ndomains:\n- domain: forex.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cityindex.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/forex-com/security/forex-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Foreign Exchange
- FX Trading
- CFD Trading
- Algorithmic Trading
- Financial Services
- Trading APIs
---
