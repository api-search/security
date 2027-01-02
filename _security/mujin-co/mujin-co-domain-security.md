---
description: ''
domains:
- caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: mujin.co.jp
  spf: true
hosts:
- cert_expires: Jun 29 14:37:08 2027 GMT
  host: mujin.co.jp
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mujin Co Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mujin Co, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Mujin Co
provider_slug: mujin-co
slug: mujin-co-domain-security
source_filename: mujin-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mujin.co.jp\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 14:37:08 2027 GMT\n  hsts: false\ndomains:\n- domain: mujin.co.jp\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mujin-co/security/mujin-co-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Robotics
- Automation
- Artificial Intelligence
- Manufacturing
---
