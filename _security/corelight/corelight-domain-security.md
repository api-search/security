---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: corelight.com
  spf: true
hosts:
- cert_expires: Jan 17 14:18:19 2027 GMT
  host: www.corelight.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: May 27 23:00:41 2027 GMT
  host: docs.corelight.com
  hsts: null
  https: true
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Corelight Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Corelight, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Corelight
provider_slug: corelight
slug: corelight-domain-security
source_filename: corelight-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.corelight.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 14:18:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.corelight.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 27 23:00:41 2027 GMT\n  hsts: null\ndomains:\n- domain: corelight.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/corelight/security/corelight-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cybersecurity
- Network Detection and Response
- Network Security
- Threat Detection
- Zeek
- Incident Response
- Security
---
