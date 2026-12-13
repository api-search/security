---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: workforcedentalstaffing.com
  spf: true
hosts:
- cert_expires: Jan 10 08:23:46 2027 GMT
  host: workforcedentalstaffing.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WORKFORCE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WORKFORCE, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: WORKFORCE
provider_slug: workforcedentalstaffing-com
slug: workforcedentalstaffing-com-domain-security
source_filename: workforcedentalstaffing-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: workforcedentalstaffing.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 08:23:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: workforcedentalstaffing.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workforcedentalstaffing-com/security/workforcedentalstaffing-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Dental Staffing
- Temp Staffing
- Permanent Placement
- DSO Services
---
