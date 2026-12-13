---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: www.nasdaqprivatemark
  spf: false
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: nasdaqprivatemarket.com
  spf: true
hosts:
- host: www.nasdaqprivatemark
  https: false
- cert_expires: Feb 19 08:27:28 2027 GMT
  host: www.nasdaqprivatemarket.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kahoona Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kahoona, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Kahoona
provider_slug: kahoona
slug: kahoona-domain-security
source_filename: kahoona-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nasdaqprivatemark\n  https: false\n- host: www.nasdaqprivatemarket.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 08:27:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: www.nasdaqprivatemark\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n- domain: nasdaqprivatemarket.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kahoona/security/kahoona-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
