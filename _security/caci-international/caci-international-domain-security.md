---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "entrust.net"
  - 0 issue "digicert.com; account=75d2027f5650a1ee197cbdc74ed7068e1be42836183312d5155c8dd7485332a5"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: caci.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - cisco
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jun 16 23:59:59 2027 GMT
  host: www.caci.com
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
name: CACI International Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CACI International, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CACI International
provider_slug: caci-international
slug: caci-international-domain-security
source_filename: caci-international-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.caci.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 16 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: caci.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"entrust.net\"\n  - 0 issue \"digicert.com; account=75d2027f5650a1ee197cbdc74ed7068e1be42836183312d5155c8dd7485332a5\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - cisco\n  - google\n  - microsoft\n  - openai\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/caci-international/security/caci-international-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Defense
- Intelligence
- Information Technology
- Cybersecurity
- Government Services
- National Security
- Company
- Fortune 1000
---
