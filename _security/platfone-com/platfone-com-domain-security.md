---
api_specs:
- filename: platfone-com-activation-report-api-openapi.yml
  format: yaml
  label: platfone-com Activation Report API
  slug: platfone-com-activation-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/platfone-com/openapi/platfone-com-activation-report-api-openapi.yml
- filename: platfone-com-catalog-api-openapi.yml
  format: yaml
  label: platfone-com Catalog API
  slug: platfone-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/platfone-com/openapi/platfone-com-catalog-api-openapi.yml
- filename: platfone-com-prices-api-openapi.yml
  format: yaml
  label: platfone-com Prices API
  slug: platfone-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/platfone-com/openapi/platfone-com-prices-api-openapi.yml
- filename: platfone-com-sms-activation-api-openapi.yml
  format: yaml
  label: platfone-com SMS Activation API
  slug: platfone-com-sms-activation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/platfone-com/openapi/platfone-com-sms-activation-api-openapi.yml
- filename: platfone-com-user-api-openapi.yml
  format: yaml
  label: platfone-com User API
  slug: platfone-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/platfone-com/openapi/platfone-com-user-api-openapi.yml
- filename: platfone-com-webhooks-api-openapi.yml
  format: yaml
  label: platfone-com Webhooks 📡 API
  slug: platfone-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/platfone-com/openapi/platfone-com-webhooks-api-openapi.yml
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
  domain: platfone.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: temp-number-api.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  8 07:18:52 2027 GMT
  host: platfone.com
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
- cert_expires: Feb  9 01:10:19 2027 GMT
  host: temp-number-api.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: platfone-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for platfone-com, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: platfone-com
provider_slug: platfone-com
slug: platfone-com-domain-security
source_filename: platfone-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: platfone.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 07:18:52 2027 GMT\n  hsts: false\n- host: temp-number-api.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 01:10:19 2027 GMT\n  hsts: null\ndomains:\n- domain: platfone.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: temp-number-api.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\
  \ []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/platfone-com/security/platfone-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Telecommunications
- SMS
- Temporary-Numbers
---
