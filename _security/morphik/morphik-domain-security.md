---
api_specs:
- filename: morphik-openapi-generated.yml
  format: yaml
  label: Morphik API
  slug: morphik-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morphik/openapi/_ae-authored/morphik-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: morphik.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jun 13 07:02:01 2027 GMT
  host: morphik.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Morphik Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Morphik, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Morphik
provider_slug: morphik
slug: morphik-domain-security
source_filename: morphik-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: morphik.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 07:02:01 2027 GMT\n  hsts: false\ndomains:\n- domain: morphik.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/morphik/security/morphik-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Accounts Payable
- Billing
- Collection
- Payroll
- Artificial Intelligence
- Back Office
- Compliance
---
