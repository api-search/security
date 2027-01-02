---
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:ssl@wealthfront.com"
  - 0 issue "amazontrust.com"
  - 0 issue "comodo.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wealthfront.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - docusign
  - facebook
  - google
  - slack
hosts:
- cert_expires: May  5 23:59:59 2027 GMT
  host: www.wealthfront.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 23:47:01 2027 GMT
  host: support.wealthfront.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Wealthfront Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wealthfront, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Wealthfront
provider_slug: wealthfront
slug: wealthfront-domain-security
source_filename: wealthfront-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wealthfront.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: support.wealthfront.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:47:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wealthfront.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:ssl@wealthfront.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"comodo.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - docusign\n  - facebook\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wealthfront/security/wealthfront-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Investment
- Portfolio Management
- Tax Optimization
- Robo-Advisor
- Wealth Management
- Cash Management
- Direct Indexing
- Financial Planning
- Fintech
---
