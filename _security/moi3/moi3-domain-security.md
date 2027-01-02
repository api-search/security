---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: moi3.com
  spf: true
hosts:
- cert_expires: Feb 13 18:45:50 2027 GMT
  host: moi3.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MOI3 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MOI3, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: MOI3
provider_slug: moi3
slug: moi3-domain-security
source_filename: moi3-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: moi3.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 18:45:50 2027 GMT\n  hsts: false\ndomains:\n- domain: moi3.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/moi3/security/moi3-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Managed IT
- Cybersecurity
- Compliance
- Web Development
- Shopify Development
- Web Hosting
- Design
- Artificial Intelligence
---
