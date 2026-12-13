---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: pushwing.com
  spf: true
hosts:
- cert_expires: Jan  7 08:29:18 2027 GMT
  host: pushwing.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pushwing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pushwing, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Pushwing
provider_slug: pushwing-com
slug: pushwing-com-domain-security
source_filename: pushwing-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pushwing.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 08:29:18 2027 GMT\n  hsts: false\ndomains:\n- domain: pushwing.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pushwing-com/security/pushwing-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Media
- Automation
- Content
---
