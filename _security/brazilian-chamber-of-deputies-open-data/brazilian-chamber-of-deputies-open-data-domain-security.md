---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: leg.br
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 24 01:51:31 2027 GMT
  host: dadosabertos.camara.leg.br
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Brazilian Chamber of Deputies Open Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brazilian Chamber of Deputies Open Data, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Brazilian Chamber of Deputies Open Data
provider_slug: brazilian-chamber-of-deputies-open-data
slug: brazilian-chamber-of-deputies-open-data-domain-security
source_filename: brazilian-chamber-of-deputies-open-data-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dadosabertos.camara.leg.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 01:51:31 2027 GMT\n  hsts: false\ndomains:\n- domain: leg.br\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brazilian-chamber-of-deputies-open-data/security/brazilian-chamber-of-deputies-open-data-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Government
- Public APIs
---
