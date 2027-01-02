---
api_specs:
- filename: odiseo-help-articles-api-openapi.yml
  format: yaml
  label: Odiseo Articles API
  slug: odiseo-help-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odiseo-help/openapi/odiseo-help-articles-api-openapi.yml
- filename: odiseo-help-sites-api-openapi.yml
  format: yaml
  label: Odiseo Sites API
  slug: odiseo-help-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odiseo-help/openapi/odiseo-help-sites-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: odiseo.help
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 07:33:22 2027 GMT
  host: odiseo.help
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 11:33:06 2027 GMT
  host: www.odiseo.help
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
name: Odiseo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Odiseo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Odiseo
provider_slug: odiseo-help
slug: odiseo-help-domain-security
source_filename: odiseo-help-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: odiseo.help\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 07:33:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.odiseo.help\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 11:33:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: odiseo.help\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/odiseo-help/security/odiseo-help-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- SEO
- Automation
- WordPress
- Shopify
- Artificial Intelligence
---
