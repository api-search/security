---
api_specs:
- filename: scrappy-gg-openapi-generated.yml
  format: yaml
  label: Scrappy.gg API
  slug: scrappy-gg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrappy-gg/openapi/_ae-authored/scrappy-gg-openapi-generated.yml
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
  domain: scrappy.gg
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 31 23:50:46 2027 GMT
  host: scrappy.gg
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
name: Scrappy.gg Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scrappy.gg, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Scrappy.gg
provider_slug: scrappy-gg
slug: scrappy-gg-domain-security
source_filename: scrappy-gg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scrappy.gg\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:50:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: scrappy.gg\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scrappy-gg/security/scrappy-gg-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud Browser
- Automation
- Lead Generation
- AI Agents
- Web Scraping
- Company
---
