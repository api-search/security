---
api_specs:
- filename: surebright-order-api-openapi.yml
  format: yaml
  label: SureBright Order API
  slug: surebright-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surebright/openapi/surebright-order-api-openapi.yml
- filename: surebright-orders-api-openapi.yml
  format: yaml
  label: SureBright Orders API
  slug: surebright-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surebright/openapi/surebright-orders-api-openapi.yml
- filename: surebright-quotes-api-openapi.yml
  format: yaml
  label: SureBright Quotes API
  slug: surebright-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surebright/openapi/surebright-quotes-api-openapi.yml
- filename: surebright-storecategory-api-openapi.yml
  format: yaml
  label: SureBright Store Category API
  slug: surebright-storecategory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surebright/openapi/surebright-storecategory-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: surebright.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - twilio
hosts:
- cert_expires: Jul  2 07:43:41 2027 GMT
  host: surebright.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SureBright Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SureBright, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SureBright
provider_slug: surebright
slug: surebright-domain-security
source_filename: surebright-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: surebright.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  2 07:43:41 2027 GMT\n  hsts: false\ndomains:\n- domain: surebright.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/surebright/security/surebright-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Warranty
- Product Protection
- Extended Warranty
- Shipping Protection
- E-Commerce
- Point-of-Sale
- Insurance
- MCP
---
