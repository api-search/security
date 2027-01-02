---
api_specs:
- filename: compsapi-com-comps-api-openapi.yml
  format: yaml
  label: compsapi-com Comps API
  slug: compsapi-com-comps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compsapi-com/openapi/compsapi-com-comps-api-openapi.yml
- filename: compsapi-com-health-api-openapi.yml
  format: yaml
  label: compsapi-com Health API
  slug: compsapi-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compsapi-com/openapi/compsapi-com-health-api-openapi.yml
- filename: compsapi-com-sold-api-openapi.yml
  format: yaml
  label: compsapi-com Sold API
  slug: compsapi-com-sold-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compsapi-com/openapi/compsapi-com-sold-api-openapi.yml
- filename: compsapi-com-usage-api-openapi.yml
  format: yaml
  label: compsapi-com Usage API
  slug: compsapi-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compsapi-com/openapi/compsapi-com-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: compsapi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 10:25:26 2027 GMT
  host: compsapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 15:05:19 2027 GMT
  host: api.compsapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: compsapi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for compsapi-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: compsapi-com
provider_slug: compsapi-com
slug: compsapi-com-domain-security
source_filename: compsapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: compsapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 10:25:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.compsapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 15:05:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: compsapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/compsapi-com/security/compsapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- eBay
- Data
- Pricing
- Marketplace
---
