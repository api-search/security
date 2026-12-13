---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:fabrice@wpformation.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-11-29'
    index:
    - alpn:
      - h2
      - h3
      target: wpformation.com
    published: true
  dnssec: true
  domain: wpformation.com
  spf: true
hosts:
- cert_expires: Jan 23 06:04:09 2027 GMT
  host: wpformation.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WPFormation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WPFormation, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: WPFormation
provider_slug: wpformation-com
slug: wpformation-com-domain-security
source_filename: wpformation-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wpformation.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 06:04:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: wpformation.com\n  dnssec: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:fabrice@wpformation.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: true\n    index:\n    - target: wpformation.com\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/wpformation-com/security/wpformation-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- WordPress
- Tutorials
- Artificial Intelligence
- Training
- Consulting
---
