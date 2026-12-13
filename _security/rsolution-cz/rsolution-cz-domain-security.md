---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: rsolution.cz
  spf: true
hosts:
- cert_expires: Feb 17 14:24:25 2027 GMT
  host: rsolution.cz
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RSolution.cz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RSolution.cz, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: RSolution.cz
provider_slug: rsolution-cz
slug: rsolution-cz-domain-security
source_filename: rsolution-cz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rsolution.cz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 14:24:25 2027 GMT\n  hsts: false\ndomains:\n- domain: rsolution.cz\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rsolution-cz/security/rsolution-cz-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
---
