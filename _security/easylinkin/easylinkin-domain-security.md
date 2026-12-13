---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: equityzen.com
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: true
  domain: easylinkin.com
  spf: true
hosts:
- cert_expires: Jun 13 23:59:59 2027 GMT
  host: equityzen.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Dec 19 23:59:59 2026 GMT
  host: www.easylinkin.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Easylinkin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Easylinkin, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Easylinkin
provider_slug: easylinkin
slug: easylinkin-domain-security
source_filename: easylinkin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: equityzen.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 23:59:59 2027 GMT\n  hsts: null\n- host: www.easylinkin.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Dec 19 23:59:59 2026 GMT\n  hsts: false\ndomains:\n- domain: equityzen.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n- domain: easylinkin.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/easylinkin/security/easylinkin-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
---
