---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kalelogistics.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
hosts:
- cert_expires: Feb 14 22:30:42 2027 GMT
  host: www.kalelogistics.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kalelogisticssolutions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kalelogisticssolutions, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kalelogisticssolutions
provider_slug: kalelogisticssolutions
slug: kalelogisticssolutions-domain-security
source_filename: kalelogisticssolutions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kalelogistics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 22:30:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: kalelogistics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kalelogisticssolutions/security/kalelogisticssolutions-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Airport Cargo Community Systems
- Port Community Systems
- Digital Trade Corridors
- Logistics Marketplace
- Freezone Management
- E-commerce Logistics
- Customs Clearance
- Freight Forwarding
---
