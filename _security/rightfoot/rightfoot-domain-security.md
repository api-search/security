---
api_specs:
- filename: rightfoot-general-availability-api-openapi.yml
  format: yaml
  label: Rightfoot General Availability API
  slug: rightfoot-general-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightfoot/openapi/rightfoot-general-availability-api-openapi.yml
- filename: rightfoot-in-development-api-openapi.yml
  format: yaml
  label: Rightfoot In Development API
  slug: rightfoot-in-development-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightfoot/openapi/rightfoot-in-development-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rightfoot.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
hosts:
- cert_expires: Mar  9 03:58:45 2027 GMT
  host: www.rightfoot.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rightfoot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rightfoot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rightfoot
provider_slug: rightfoot
slug: rightfoot-domain-security
source_filename: rightfoot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rightfoot.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 03:58:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rightfoot.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rightfoot/security/rightfoot-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Payments
- Lender Tools
- Real-Time Data
---
