---
description: ''
domains:
- bimi: false
  caa:
  - sma-web-alb-483011900.eu-central-1.elb.amazonaws.com.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: zeversolar.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 26 00:39:37 2027 GMT
  host: zeversolar.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zevercloud (Zeversolar) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zevercloud (Zeversolar), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Zevercloud (Zeversolar)
provider_slug: zeversolar
slug: zeversolar-domain-security
source_filename: zeversolar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zeversolar.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 00:39:37 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: zeversolar.com\n  dnssec: false\n  caa:\n  - sma-web-alb-483011900.eu-central-1.elb.amazonaws.com.\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zeversolar/security/zeversolar-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Solar
- Energy
- Germany
- Ceased-Operations
---
