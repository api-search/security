---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: true
  domain: zadely.com
  spf: true
hosts:
- cert_expires: Jan 30 08:42:37 2027 GMT
  host: zadely.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zadely Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zadely, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Zadely
provider_slug: zadely-com
slug: zadely-com-domain-security
source_filename: zadely-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zadely.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 08:42:37 2027 GMT\n  hsts: false\ndomains:\n- domain: zadely.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zadely-com/security/zadely-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Artificial Intelligence
- Gaming
- Browser
- Platform
- Community
---
