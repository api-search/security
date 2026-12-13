---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: bossastudios.com
  spf: true
hosts:
- cert_expires: Jan 25 08:39:58 2027 GMT
  host: www.bossastudios.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bossa Studios Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bossa Studios, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bossa Studios
provider_slug: bossa-studios
slug: bossa-studios-domain-security
source_filename: bossa-studios-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bossastudios.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 08:39:58 2027 GMT\n  hsts: false\ndomains:\n- domain: bossastudios.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bossa-studios/security/bossa-studios-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
