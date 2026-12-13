---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: laserax.com
  spf: true
hosts:
- cert_expires: Jan 26 12:43:26 2027 GMT
  host: www.laserax.com
  hsts: true
  hsts_max_age: 300
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Laserax Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Laserax, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Laserax
provider_slug: laserax
slug: laserax-domain-security
source_filename: laserax-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.laserax.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 12:43:26 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: laserax.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/laserax/security/laserax-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Lasers
- Manufacturing
- Industrial
- Laser Solutions
---
