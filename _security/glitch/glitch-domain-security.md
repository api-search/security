---
description: ''
domains:
- caa:
  - 0 issue "certainly.com"
  - 0 iodef "mailto:security@fastly.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: glitch.com
  spf: true
hosts:
- cert_expires: Dec 31 04:16:59 2026 GMT
  host: glitch.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Glitch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Glitch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Glitch
provider_slug: glitch
slug: glitch-domain-security
source_filename: glitch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: glitch.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 04:16:59 2026 GMT\n  hsts: false\ndomains:\n- domain: glitch.com\n  dnssec: false\n  caa:\n  - 0 issue \"certainly.com\"\n  - 0 iodef \"mailto:security@fastly.com\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/glitch/security/glitch-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Web Development
- Collaboration
- Hosting
- Node.js
- Community
---
