---
api_specs:
- filename: oecd-data-api-openapi.yml
  format: yaml
  label: OECD Data API
  slug: oecd-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oecd/openapi/oecd-data-api-openapi.yml
- filename: oecd-structure-api-openapi.yml
  format: yaml
  label: OECD Structure API
  slug: oecd-structure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oecd/openapi/oecd-structure-api-openapi.yml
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
  domain: oecd.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - cisco
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 18 06:33:07 2027 GMT
  host: www.oecd.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 06:33:07 2027 GMT
  host: sdmx.oecd.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OECD Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OECD, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OECD
provider_slug: oecd
slug: oecd-domain-security
source_filename: oecd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.oecd.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 06:33:07 2027 GMT\n  hsts: null\n- host: sdmx.oecd.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 06:33:07 2027 GMT\n  hsts: null\ndomains:\n- domain: oecd.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oecd/security/oecd-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Data
- Statistics
- Economics
- SDMX
---
