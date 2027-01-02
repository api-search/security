---
api_specs:
- filename: reversinglabs-openapi-generated.yml
  format: yaml
  label: ReversingLabs API
  slug: reversinglabs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reversinglabs/openapi/_ae-authored/reversinglabs-openapi-generated.yml
- filename: reversinglabs-spectra-assure-portal-public-api-openapi.yml
  format: yaml
  label: ReversingLabs Spectra Assure Portal Public Api API
  slug: reversinglabs-spectra-assure-portal-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reversinglabs/openapi/_original/reversinglabs-spectra-assure-portal-public-api-openapi.yml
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
  domain: reversinglabs.com
  mta_sts: true
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - hubspot
  - microsoft
  - openai
  - zendesk
hosts:
- cert_expires: Mar  3 04:21:44 2027 GMT
  host: www.reversinglabs.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ReversingLabs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ReversingLabs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ReversingLabs
provider_slug: reversinglabs
slug: reversinglabs-domain-security
source_filename: reversinglabs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.reversinglabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 04:21:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: reversinglabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zendesk\n  mx: 6\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reversinglabs/security/reversinglabs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Software Supply Chain Security
- Threat Intelligence
- Malware Analysis
- Cloud Security
---
