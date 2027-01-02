---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issuemail "sectigo.com"
  - 0 issuewild "sectigo.com"
  - 0 iodef "mailto:caa-reports@icann.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: iana.org
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - anthropic
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 17 22:49:54 2027 GMT
  host: www.iana.org
  hsts: true
  hsts_max_age: 48211200
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 21 07:01:13 2027 GMT
  host: data.iana.org
  hsts: true
  hsts_max_age: 48211200
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Internet Assigned Numbers Authority Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Internet Assigned Numbers Authority, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Internet Assigned Numbers Authority
provider_slug: internet-assigned-numbers-authority
slug: internet-assigned-numbers-authority-domain-security
source_filename: internet-assigned-numbers-authority-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.iana.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 22:49:54 2027 GMT\n  hsts: true\n  hsts_max_age: 48211200\n- host: data.iana.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 07:01:13 2027 GMT\n  hsts: true\n  hsts_max_age: 48211200\ndomains:\n- domain: iana.org\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuemail \"sectigo.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 iodef \"mailto:caa-reports@icann.org\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - anthropic\n  - docusign\n\
  \  - google\n  - microsoft\n  - openai\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/internet-assigned-numbers-authority/security/internet-assigned-numbers-authority-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Domains
- DNS
- IP Addressing
- Media Types
- Protocol
- Standards
- Timezone
---
