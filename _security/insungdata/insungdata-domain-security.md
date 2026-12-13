---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: insungdata.com
  spf: true
hosts:
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: insungdata.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Insungdata Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Insungdata, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Insungdata
provider_slug: insungdata
slug: insungdata-domain-security
source_filename: insungdata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: insungdata.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: insungdata.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/insungdata/security/insungdata-domain-security.yml
summary_line: TLSv1.2 · HSTS
tags:
- Company
- Logistics
- Mobility
- South Korea
- Transportation
---
