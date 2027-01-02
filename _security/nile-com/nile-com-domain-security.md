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
  domain: nilesecure.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Feb 13 07:50:36 2027 GMT
  host: nilesecure.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 27 01:40:00 2027 GMT
  host: my.nilesecure.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nile Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nile, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nile
provider_slug: nile-com
slug: nile-com-domain-security
source_filename: nile-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nilesecure.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 07:50:36 2027 GMT\n  hsts: false\n- host: my.nilesecure.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 01:40:00 2027 GMT\n  hsts: false\ndomains:\n- domain: nilesecure.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - docusign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nile-com/security/nile-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Networking
- Enterprise Networking
- Network as a Service
- NaaS
- Wi-Fi
- LAN
- Campus Networking
- Branch Networking
- Zero Trust
- Zero Trust Networking
- SASE
- SSE
- Network Security
- Network Automation
- AIOps
- AI Native Networking
- Autonomous Networking
- Cloud-Managed Networking
- Digital Twin
- Webhook
---
