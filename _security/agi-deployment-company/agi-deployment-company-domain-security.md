---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: agideploy.co
  spf: false
hosts:
- cert_expires: Feb 28 16:26:43 2027 GMT
  host: agideploy.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AGI Deployment Company Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AGI Deployment Company, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: AGI Deployment Company
provider_slug: agi-deployment-company
slug: agi-deployment-company-domain-security
source_filename: agi-deployment-company-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agideploy.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 16:26:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: agideploy.co\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agi-deployment-company/security/agi-deployment-company-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Artificial General Intelligence
- Engineering
---
