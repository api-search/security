---
api_specs:
- filename: unstuckapi-com-balance-api-openapi.yml
  format: yaml
  label: Unstuck Balance API
  slug: unstuckapi-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unstuckapi-com/openapi/unstuckapi-com-balance-api-openapi.yml
- filename: unstuckapi-com-checkout-api-openapi.yml
  format: yaml
  label: Unstuck Checkout API
  slug: unstuckapi-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unstuckapi-com/openapi/unstuckapi-com-checkout-api-openapi.yml
- filename: unstuckapi-com-tools-api-openapi.yml
  format: yaml
  label: Unstuck Tools API
  slug: unstuckapi-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unstuckapi-com/openapi/unstuckapi-com-tools-api-openapi.yml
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
  domain: unstuckapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  3 11:53:30 2027 GMT
  host: unstuckapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Unstuck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unstuck, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Unstuck
provider_slug: unstuckapi-com
slug: unstuckapi-com-domain-security
source_filename: unstuckapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unstuckapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 11:53:30 2027 GMT\n  hsts: false\ndomains:\n- domain: unstuckapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unstuckapi-com/security/unstuckapi-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Lead Generation
- AI Agents
- Data API
- Pay-per-call
- Market Research
- SEC Data
---
