---
api_specs:
- filename: xnotepadai-com-openapi-generated.yml
  format: yaml
  label: xNotePadAI API
  slug: xnotepadai-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xnotepadai-com/openapi/_ae-authored/xnotepadai-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "0 issue \"comodoca.com\""
  - 0 issue "0 issue \"digicert.com\""
  - 0 issue "0 issue \"letsencrypt.org\""
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: xnotepadai.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Feb 14 19:03:53 2027 GMT
  host: xnotepadai.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 19:03:53 2027 GMT
  host: www.xnotepadai.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: xNotePadAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for xNotePadAI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: xNotePadAI
provider_slug: xnotepadai-com
slug: xnotepadai-com-domain-security
source_filename: xnotepadai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xnotepadai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 19:03:53 2027 GMT\n  hsts: false\n- host: www.xnotepadai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 19:03:53 2027 GMT\n  hsts: false\ndomains:\n- domain: xnotepadai.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"0 issue \\\"comodoca.com\\\"\"\n  - 0 issue \"0 issue \\\"digicert.com\\\"\"\n  - 0 issue \"0 issue \\\"letsencrypt.org\\\"\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n\
  \  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xnotepadai-com/security/xnotepadai-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Notepad
- Artificial Intelligence
- Privacy
- Free
- Productivity
---
