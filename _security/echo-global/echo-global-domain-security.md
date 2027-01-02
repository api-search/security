---
api_specs:
- filename: echo-global-documents-api-openapi.yml
  format: yaml
  label: Echo Global Logistics Documents API
  slug: echo-global-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echo-global/openapi/echo-global-documents-api-openapi.yml
- filename: echo-global-health-api-openapi.yml
  format: yaml
  label: Echo Global Logistics Health API
  slug: echo-global-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echo-global/openapi/echo-global-health-api-openapi.yml
- filename: echo-global-ping-api-openapi.yml
  format: yaml
  label: Echo Global Logistics Ping API
  slug: echo-global-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echo-global/openapi/echo-global-ping-api-openapi.yml
- filename: echo-global-query-api-openapi.yml
  format: yaml
  label: Echo Global Logistics Query API
  slug: echo-global-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echo-global/openapi/echo-global-query-api-openapi.yml
- filename: echo-global-quotes-api-openapi.yml
  format: yaml
  label: Echo Global Logistics Quotes API
  slug: echo-global-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echo-global/openapi/echo-global-quotes-api-openapi.yml
- filename: echo-global-rates-api-openapi.yml
  format: yaml
  label: Echo Global Logistics Rates API
  slug: echo-global-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echo-global/openapi/echo-global-rates-api-openapi.yml
- filename: echo-global-shipments-api-openapi.yml
  format: yaml
  label: Echo Global Logistics Shipments API
  slug: echo-global-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echo-global/openapi/echo-global-shipments-api-openapi.yml
- filename: echo-global-token-api-openapi.yml
  format: yaml
  label: Echo Global Logistics Token API
  slug: echo-global-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echo-global/openapi/echo-global-token-api-openapi.yml
- filename: echosync-carrier-api.json
  format: json
  label: EchoSync Carrier API
  slug: carrier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echo-global/openapi/echosync-carrier-api.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: echo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jan 31 08:56:57 2027 GMT
  host: www.echo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: api.echo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: restapi.echo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Echo Global Logistics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Echo Global Logistics, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Echo Global Logistics
provider_slug: echo-global
slug: echo-global-domain-security
source_filename: echo-global-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.echo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 08:56:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.echo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: null\n- host: restapi.echo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: echo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/echo-global/security/echo-global-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Freight
- Logistics
- Shipping
- LTL
- Truckload
- Freight Brokerage
- Transportation
- Supply Chain
---
