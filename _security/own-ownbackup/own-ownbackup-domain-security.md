---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: owndata.com
  spf: true
hosts:
- cert_expires: Jan 20 11:32:03 2027 GMT
  host: www.owndata.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Own (OwnBackup) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Own (OwnBackup), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Own (OwnBackup)
provider_slug: own-ownbackup
slug: own-ownbackup-domain-security
source_filename: own-ownbackup-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.owndata.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 11:32:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: owndata.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/own-ownbackup/security/own-ownbackup-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Infrastructure
- Data Protection
- Backup
- Recovery
- Data Security
- Compliance
- Salesforce
- Software-as-a-Service
---
