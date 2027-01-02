---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "sectigo.com"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:hostmaster@abainfra.net"
  - 0 issue "pki.goog"
  - 0 issue "swisssign.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: abacus.ch
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - google
  - microsoft
  - miro
  - openai
hosts:
- host: abacus.ch
  https: false
  https_record:
    present: false
- cert_expires: Mar  3 09:23:17 2027 GMT
  host: www.abacus.ch
  hsts: true
  hsts_max_age: 31536000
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
name: Abacus (Swiss ERP) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Abacus (Swiss ERP), probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Abacus (Swiss ERP)
provider_slug: abacus-ch
slug: abacus-ch-domain-security
source_filename: abacus-ch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: abacus.ch\n  https_record:\n    present: false\n  https: false\n- host: www.abacus.ch\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 09:23:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: abacus.ch\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:hostmaster@abainfra.net\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"swisssign.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n   \
  \ checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/abacus-ch/security/abacus-ch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- ERP
- Finance
- Human Resources
- Procurement
- Manufacturing
---
