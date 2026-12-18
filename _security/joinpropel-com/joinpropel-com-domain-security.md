---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: propel.app
  spf: true
hosts:
- cert_expires: Mar  4 01:43:46 2027 GMT
  host: www.propel.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Propel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Propel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Propel
provider_slug: joinpropel-com
slug: joinpropel-com-domain-security
source_filename: joinpropel-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.propel.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 01:43:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: propel.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/joinpropel-com/security/joinpropel-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Government Benefits
- SNAP
- EBT
- Consumer App
- Social Impact
---
