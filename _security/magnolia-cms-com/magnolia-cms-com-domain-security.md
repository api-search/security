---
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "letsencrypt.org"
  - 128 issuewild "amazontrust.com"
  - 128 issuewild "letsencrypt.org"
  - 0 issue "rapidssl.com"
  - 0 issuewild "rapidssl.com"
  - 128 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: magnolia-cms.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb  5 09:22:01 2027 GMT
  host: magnolia-cms.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 05:55:45 2027 GMT
  host: dev.magnolia-cms.com
  hsts: true
  hsts_max_age: 3153600000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Magnolia DXP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Magnolia DXP, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Magnolia DXP
provider_slug: magnolia-cms-com
slug: magnolia-cms-com-domain-security
source_filename: magnolia-cms-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: magnolia-cms.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 09:22:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.magnolia-cms.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:55:45 2027 GMT\n  hsts: true\n  hsts_max_age: 3153600000\ndomains:\n- domain: magnolia-cms.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"letsencrypt.org\"\n  - 128 issuewild \"amazontrust.com\"\n  - 128 issuewild \"letsencrypt.org\"\n  - 0 issue \"rapidssl.com\"\n  - 0 issuewild \"rapidssl.com\"\n  - 128 issue \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/magnolia-cms-com/security/magnolia-cms-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- DXP
- Content Management
- Artificial Intelligence
- Enterprise
---
