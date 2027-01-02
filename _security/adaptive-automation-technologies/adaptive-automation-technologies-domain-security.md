---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: adaptive.live
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - hubspot
hosts:
- cert_expires: Jan 28 20:04:35 2027 GMT
  host: adaptive.live
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 05:04:27 2027 GMT
  host: documentation.adaptive.live
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: app.adaptive.live
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Adaptive Automation Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adaptive Automation Technologies, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Adaptive Automation Technologies
provider_slug: adaptive-automation-technologies
slug: adaptive-automation-technologies-domain-security
source_filename: adaptive-automation-technologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: adaptive.live\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 20:04:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: documentation.adaptive.live\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 05:04:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.adaptive.live\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: adaptive.live\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/adaptive-automation-technologies/security/adaptive-automation-technologies-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- Privileged Access Management
- Identity and Access Management
- Data Security
- Agents
- MCP
- Infrastructure
- Database
- Kubernetes
- Compliance
- Audit
---
