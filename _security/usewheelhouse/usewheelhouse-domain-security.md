---
api_specs:
- filename: usewheelhouse-openapi-generated.yml
  format: yaml
  label: Wheelhouse API
  slug: usewheelhouse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewheelhouse/openapi/_ae-authored/usewheelhouse-openapi-generated.yml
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
  domain: usewheelhouse.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Apr 26 23:59:59 2027 GMT
  host: www.usewheelhouse.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 04:14:06 2027 GMT
  host: docs.usewheelhouse.com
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
name: Wheelhouse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wheelhouse, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Wheelhouse
provider_slug: usewheelhouse
slug: usewheelhouse-domain-security
source_filename: usewheelhouse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.usewheelhouse.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 23:59:59 2027 GMT\n  hsts: false\n- host: docs.usewheelhouse.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 04:14:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: usewheelhouse.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usewheelhouse/security/usewheelhouse-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Revenue Management
- Short-Term Rental
- Mid-Term Rentals
- Pricing API
- Analytics
---
