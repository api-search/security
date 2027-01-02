---
api_specs:
- filename: ripe-insurance-content-api-openapi.yml
  format: yaml
  label: Ripe Insurance Content API
  slug: ripe-insurance-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ripe-insurance/openapi/ripe-insurance-content-api-openapi.yml
- filename: ripe-insurance-media-api-openapi.yml
  format: yaml
  label: Ripe Insurance Media API
  slug: ripe-insurance-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ripe-insurance/openapi/ripe-insurance-media-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ripeinsurance.co.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Jun 29 04:57:38 2027 GMT
  host: www.ripeinsurance.co.uk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ripe Insurance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ripe Insurance, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ripe Insurance
provider_slug: ripe-insurance
slug: ripe-insurance-domain-security
source_filename: ripe-insurance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ripeinsurance.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 04:57:38 2027 GMT\n  hsts: false\ndomains:\n- domain: ripeinsurance.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ripe-insurance/security/ripe-insurance-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Insurance
- United Kingdom
- Insurtech
- Managing General Agent
- Specialist Insurance
- Personal Lines
- Small Business Insurance
- Underwriting
- Direct to Consumer
- Brokerage
---
