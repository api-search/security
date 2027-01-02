---
api_specs:
- filename: electra.aero-news-api-openapi.yml
  format: yaml
  label: Electra.aero News API
  slug: electra.aero-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electra.aero/openapi/electra.aero-news-api-openapi.yml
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
  domain: electra.aero
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Mar 14 02:12:00 2027 GMT
  host: electra.aero
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Electra.aero Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Electra.aero, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Electra.aero
provider_slug: electra.aero
slug: electra.aero-domain-security
source_filename: electra.aero-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: electra.aero\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 02:12:00 2027 GMT\n  hsts: false\ndomains:\n- domain: electra.aero\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/electra.aero/security/electra.aero-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Aerospace
- Aviation
- Aircraft Manufacturing
- Advanced Air Mobility
- Electric Aviation
- Hybrid-Electric Propulsion
- Regional Air Mobility
- Defense
- Transportation
- Content
- Company
---
