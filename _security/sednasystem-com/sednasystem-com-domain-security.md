---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: sednasystem.com
  spf: true
hosts:
- cert_expires: Feb 14 23:59:59 2027 GMT
  host: sednasystem.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sedna Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sedna, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sedna
provider_slug: sednasystem-com
slug: sednasystem-com-domain-security
source_filename: sednasystem-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sednasystem.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: sednasystem.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sednasystem-com/security/sednasystem-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Charter
- Fleet Management
- Software-as-a-Service
- Maritime
---
