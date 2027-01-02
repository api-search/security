---
description: ''
domains:
- bimi: false
  caa:
  - cloud-loadbalancer.fermyon.com.
  - tf-lb-20230512100548813600000002-56f33b69e309d1c9.elb.us-east-1.amazonaws.com.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: spinframework.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 18 01:39:55 2027 GMT
  host: spinframework.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Spin
provider_slug: spin
slug: spin-domain-security
source_filename: spin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spinframework.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 01:39:55 2027 GMT\n  hsts: false\ndomains:\n- domain: spinframework.dev\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - cloud-loadbalancer.fermyon.com.\n  - tf-lb-20230512100548813600000002-56f33b69e309d1c9.elb.us-east-1.amazonaws.com.\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spin/security/spin-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Cloud-Native
- Microservices
- Serverless
- WebAssembly
---
