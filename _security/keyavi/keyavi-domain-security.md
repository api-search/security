---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: true
  domain: keyavi.com
  spf: true
hosts:
- cert_expires: Mar 14 23:59:59 2027 GMT
  host: keyavi.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Keyavi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Keyavi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Keyavi
provider_slug: keyavi
slug: keyavi-domain-security
source_filename: keyavi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: keyavi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: keyavi.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/keyavi/security/keyavi-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Data-Centric Security
- File Protection
- Policy‑Based Access
- Secure File Sharing
---
