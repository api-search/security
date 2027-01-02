---
api_specs:
- filename: meld-headless-api-openapi.yml
  format: yaml
  label: Meld.io Headless API
  slug: meld-headless-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meld/openapi/meld-headless-api-openapi.yml
- filename: meld-retail-ramp-api-openapi.yml
  format: yaml
  label: Meld.io Retail Ramp API
  slug: meld-retail-ramp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meld/openapi/meld-retail-ramp-api-openapi.yml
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
  domain: meld.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jan 25 13:07:41 2027 GMT
  host: www.meld.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 30 00:37:51 2027 GMT
  host: api-sb.meld.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 30 19:08:16 2027 GMT
  host: api.meld.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Meld.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Meld.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Meld.io
provider_slug: meld
slug: meld-domain-security
source_filename: meld-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.meld.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 13:07:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-sb.meld.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 00:37:51 2027 GMT\n  hsts: null\n- host: api.meld.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 19:08:16 2027 GMT\n  hsts: null\ndomains:\n- domain: meld.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/meld/security/meld-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Integration
- Fintech
- API Platform
- Stablecoins
- Digital Assets
- Enterprise
---
