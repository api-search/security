---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: true
  domain: thestackunderflow.com
  spf: false
hosts:
- cert_expires: Jan 17 21:43:48 2027 GMT
  host: thestackunderflow.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Stack Underflow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Stack Underflow, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: The Stack Underflow
provider_slug: thestackunderflow-com
slug: thestackunderflow-com-domain-security
source_filename: thestackunderflow-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thestackunderflow.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 21:43:48 2027 GMT\n  hsts: false\ndomains:\n- domain: thestackunderflow.com\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thestackunderflow-com/security/thestackunderflow-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Artificial Intelligence
- Java
- Spring
- Tutorials
- Development
---
