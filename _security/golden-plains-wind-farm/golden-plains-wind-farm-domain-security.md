---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: goldenplainswindfarm.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 20 08:09:33 2027 GMT
  host: goldenplainswindfarm.com.au
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Golden Plains Wind Farm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Golden Plains Wind Farm, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Golden Plains Wind Farm
provider_slug: golden-plains-wind-farm
slug: golden-plains-wind-farm-domain-security
source_filename: golden-plains-wind-farm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: goldenplainswindfarm.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 08:09:33 2027 GMT\n  hsts: false\ndomains:\n- domain: goldenplainswindfarm.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/golden-plains-wind-farm/security/golden-plains-wind-farm-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
