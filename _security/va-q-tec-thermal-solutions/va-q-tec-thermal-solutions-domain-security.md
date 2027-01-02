---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: va-q-tec.com
  spf: true
hosts:
- cert_expires: Feb 24 18:40:40 2027 GMT
  host: va-q-tec.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Va Q Tec Thermal Solutions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Va Q Tec Thermal Solutions, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Va Q Tec Thermal Solutions
provider_slug: va-q-tec-thermal-solutions
slug: va-q-tec-thermal-solutions-domain-security
source_filename: va-q-tec-thermal-solutions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: va-q-tec.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 18:40:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: va-q-tec.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/va-q-tec-thermal-solutions/security/va-q-tec-thermal-solutions-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Thermal Packaging
- Sustainability
- Supply Chain
- Vacuum Insulation
---
