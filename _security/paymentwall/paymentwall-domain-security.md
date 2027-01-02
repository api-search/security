---
api_specs:
- filename: paymentwall-openapi-generated.yml
  format: yaml
  label: Paymentwall API
  slug: paymentwall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymentwall/openapi/_ae-authored/paymentwall-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: paymentwall.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 27 17:40:02 2027 GMT
  host: www.paymentwall.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Paymentwall Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Paymentwall, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Paymentwall
provider_slug: paymentwall
slug: paymentwall-domain-security
source_filename: paymentwall-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.paymentwall.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 27 17:40:02 2027 GMT\n  hsts: false\ndomains:\n- domain: paymentwall.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paymentwall/security/paymentwall-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Payments
- Fintech
- E-Commerce
- Gaming
- Software-as-a-Service
---
