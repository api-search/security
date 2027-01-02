---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 issue "certainly.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: true
  domain: lumapps.com
  spf: true
hosts:
- cert_expires: Feb 13 23:01:54 2027 GMT
  host: www.lumapps.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LumApps Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LumApps, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: LumApps
provider_slug: lumapps
slug: lumapps-domain-security
source_filename: lumapps-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lumapps.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:01:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lumapps.com\n  dnssec: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"certainly.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lumapps/security/lumapps-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Digital Workplace
- Collaboration
- Enterprise
- Intranet
- Communications
- Employee Engagement
- Frontline
- Software-as-a-Service
---
