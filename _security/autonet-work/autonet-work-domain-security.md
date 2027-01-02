---
api_specs:
- filename: autonet-work-utils-api-openapi.yml
  format: yaml
  label: Autonet Utils API
  slug: autonet-work-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autonet-work/openapi/autonet-work-utils-api-openapi.yml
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
  domain: autonet.work
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 13 08:32:28 2027 GMT
  host: autonet.work
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Autonet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Autonet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Autonet
provider_slug: autonet-work
slug: autonet-work-domain-security
source_filename: autonet-work-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: autonet.work\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 08:32:28 2027 GMT\n  hsts: false\ndomains:\n- domain: autonet.work\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autonet-work/security/autonet-work-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Internet
- Utilities
- Agents
- Monitoring
---
