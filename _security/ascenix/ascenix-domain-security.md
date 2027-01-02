---
description: ''
domains:
- bimi: false
  caa:
  - ayd4obvn.up.railway.app.
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: ascenix.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  2 16:53:41 2027 GMT
  host: www.ascenix.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 14:09:45 2027 GMT
  host: dashboard.ascenix.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ascenix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ascenix, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=quarantine).'
provider_name: Ascenix
provider_slug: ascenix
slug: ascenix-domain-security
source_filename: ascenix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ascenix.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 16:53:41 2027 GMT\n  hsts: false\n- host: dashboard.ascenix.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 14:09:45 2027 GMT\n  hsts: false\ndomains:\n- domain: ascenix.co\n  dnssec: true\n  caa:\n  - ayd4obvn.up.railway.app.\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ascenix/security/ascenix-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Senior Care
- Long-Term Care
- Healthcare
- Compliance
- Electronic Health Records
- MCP
- Artificial Intelligence
---
