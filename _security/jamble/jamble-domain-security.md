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
  domain: jamble.com
  spf: true
hosts:
- cert_expires: Jan 20 16:00:28 2027 GMT
  host: www.jamble.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Jamble Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jamble, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Jamble
provider_slug: jamble
slug: jamble-domain-security
source_filename: jamble-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.jamble.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 16:00:28 2027 GMT\n  hsts: null\ndomains:\n- domain: jamble.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jamble/security/jamble-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Marketplace
- Live Shopping
- Collectibles
- E-Commerce
- Brazil
---
