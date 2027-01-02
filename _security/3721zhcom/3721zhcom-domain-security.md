---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 3721zh.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 16 09:32:24 2027 GMT
  host: www.3721zh.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 3721zh.com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 3721zh.com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: 3721zh.com
provider_slug: 3721zhcom
slug: 3721zhcom-domain-security
source_filename: 3721zhcom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.3721zh.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 16 09:32:24 2027 GMT\n  hsts: false\ndomains:\n- domain: 3721zh.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/3721zhcom/security/3721zhcom-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- E-Commerce
- Retail
- Software-as-a-Service
- Marketing
- Loyalty
- Supply Chain
- Food and Beverage
- Local Commerce
- Private Domain Traffic
- WeChat Mini Programs
- China
---
