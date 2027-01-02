---
description: ''
domains:
- bimi: false
  caa:
  - 4 issue "amazontrust.com"
  - 5 issue "awstrust.com"
  - 6 issue "amazonaws.com"
  - 0 issue "entrust.net"
  - 1 issue "letsencrypt.org"
  - 2 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: virtusa.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - cisco
hosts:
- cert_expires: Mar 17 11:53:30 2027 GMT
  host: www.virtusa.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Virtusa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Virtusa, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Virtusa
provider_slug: virtusa
slug: virtusa-domain-security
source_filename: virtusa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.virtusa.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 11:53:30 2027 GMT\n  hsts: null\ndomains:\n- domain: virtusa.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 4 issue \"amazontrust.com\"\n  - 5 issue \"awstrust.com\"\n  - 6 issue \"amazonaws.com\"\n  - 0 issue \"entrust.net\"\n  - 1 issue \"letsencrypt.org\"\n  - 2 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - cisco\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/virtusa/security/virtusa-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Enterprise
- Digital Engineering
- IT Services
- Consulting
- Cloud
- Outsourcing
---
