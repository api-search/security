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
  domain: cccis.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: cccsecureshare.com
  spf: true
hosts:
- cert_expires: Jan 16 04:02:19 2027 GMT
  host: www.cccis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  4 05:51:20 2027 GMT
  host: www.cccsecureshare.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 23 06:06:57 2027 GMT
  host: api.cccsecureshare.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CCC Intelligent Solutions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CCC Intelligent Solutions, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CCC Intelligent Solutions
provider_slug: ccc-intelligent-solutions
slug: ccc-intelligent-solutions-domain-security
source_filename: ccc-intelligent-solutions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cccis.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 04:02:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.cccsecureshare.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 05:51:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.cccsecureshare.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 06:06:57 2027 GMT\n  hsts: null\ndomains:\n- domain: cccis.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n- domain: cccsecureshare.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ccc-intelligent-solutions/security/ccc-intelligent-solutions-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- United States
- Property and Casualty
- Claims
- Auto Physical Damage
- Collision Repair
- Insurtech
- Claims Technology
- CIECA
- OAuth
- Authentication
---
