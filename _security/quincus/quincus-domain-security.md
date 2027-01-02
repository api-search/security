---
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
  domain: quincus.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 17 16:45:38 2027 GMT
  host: quincus.com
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
name: Quincus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quincus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Quincus
provider_slug: quincus
slug: quincus-domain-security
source_filename: quincus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quincus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 16:45:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: quincus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quincus/security/quincus-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Logistics
- Optimization
- Simulation
- Supply Chain
- Software-as-a-Service
---
