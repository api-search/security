---
api_specs:
- filename: sendmypaper-com-enterprise-inquiries-api-openapi.yml
  format: yaml
  label: Sendpaper Enterprise Inquiries API
  slug: sendmypaper-com-enterprise-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmypaper-com/openapi/sendmypaper-com-enterprise-inquiries-api-openapi.yml
- filename: sendmypaper-com-letters-api-openapi.yml
  format: yaml
  label: Sendpaper Letters API
  slug: sendmypaper-com-letters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmypaper-com/openapi/sendmypaper-com-letters-api-openapi.yml
- filename: sendmypaper-com-orders-api-openapi.yml
  format: yaml
  label: Sendpaper Orders API
  slug: sendmypaper-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmypaper-com/openapi/sendmypaper-com-orders-api-openapi.yml
- filename: sendmypaper-com-postcards-api-openapi.yml
  format: yaml
  label: Sendpaper Postcards API
  slug: sendmypaper-com-postcards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmypaper-com/openapi/sendmypaper-com-postcards-api-openapi.yml
- filename: sendmypaper-com-pricing-api-openapi.yml
  format: yaml
  label: Sendpaper Pricing API
  slug: sendmypaper-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmypaper-com/openapi/sendmypaper-com-pricing-api-openapi.yml
- filename: sendmypaper-com-products-api-openapi.yml
  format: yaml
  label: Sendpaper Products API
  slug: sendmypaper-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmypaper-com/openapi/sendmypaper-com-products-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sendmypaper.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 00:55:35 2027 GMT
  host: sendmypaper.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 21:26:26 2027 GMT
  host: docs.sendmypaper.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sendpaper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sendpaper, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sendpaper
provider_slug: sendmypaper-com
slug: sendmypaper-com-domain-security
source_filename: sendmypaper-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sendmypaper.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 00:55:35 2027 GMT\n  hsts: false\n- host: docs.sendmypaper.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 21:26:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sendmypaper.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sendmypaper-com/security/sendmypaper-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Mail
- Automation
---
