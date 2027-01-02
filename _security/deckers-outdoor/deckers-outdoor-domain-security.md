---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "entrust.net"
  - 0 issuewild "godaddy.com"
  - 0 iodef "mailto:caa@deckers.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "entrust.net"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: deckers.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - openai
hosts:
- cert_expires: Apr 16 23:59:59 2027 GMT
  host: www.deckers.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Deckers Outdoor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Deckers Outdoor, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Deckers Outdoor
provider_slug: deckers-outdoor
slug: deckers-outdoor-domain-security
source_filename: deckers-outdoor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.deckers.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 16 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: deckers.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"entrust.net\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 iodef \"mailto:caa@deckers.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"entrust.net\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deckers-outdoor/security/deckers-outdoor-domain-security.yml
summary_line: TLSv1.2 · DNSSEC · DMARC
tags:
- Brands
- Culture
- Careers
- Investor
- Responsibility
- Press Releases
---
