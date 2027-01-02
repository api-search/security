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
  domain: hbfuller.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - cisco
  - google
  - miro
hosts:
- cert_expires: Feb 24 18:11:16 2027 GMT
  host: www.hbfuller.com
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
- host: developer.hbfuller.com
  https: false
  https_record:
    present: false
- host: api.hbfuller.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: H.B. Fuller Company Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for H.B. Fuller Company, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: H.B. Fuller Company
provider_slug: h-b-fuller
slug: h-b-fuller-domain-security
source_filename: h-b-fuller-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hbfuller.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 18:11:16 2027 GMT\n  hsts: false\n- host: developer.hbfuller.com\n  https_record:\n    present: false\n  https: false\n- host: api.hbfuller.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: hbfuller.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - cisco\n  - google\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/h-b-fuller/security/h-b-fuller-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Adhesives
- Sealants
- Chemicals
---
