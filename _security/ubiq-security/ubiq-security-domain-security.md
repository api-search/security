---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "certainly.com"
  - 0 issuewild "amazontrust.com"
  - 0 issue "certainly.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ubiqsecurity.com
  mta_sts: true
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Feb 21 01:48:23 2027 GMT
  host: www.ubiqsecurity.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ubiq Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ubiq Security, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ubiq Security
provider_slug: ubiq-security
slug: ubiq-security-domain-security
source_filename: ubiq-security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ubiqsecurity.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 01:48:23 2027 GMT\n  hsts: false\ndomains:\n- domain: ubiqsecurity.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"certainly.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issue \"certainly.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ubiq-security/security/ubiq-security-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Data Security
- Encryption
- Tokenization
- Data Masking
- Post-Quantum Cryptography
- Key Management
- Identity
---
