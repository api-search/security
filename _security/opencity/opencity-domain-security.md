---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: opencity.org
  spf: true
hosts:
- cert_expires: Mar 11 15:00:42 2027 GMT
  host: opencity.org
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Opencity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Opencity, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Opencity
provider_slug: opencity
slug: opencity-domain-security
source_filename: opencity-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opencity.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 15:00:42 2027 GMT\n  hsts: false\ndomains:\n- domain: opencity.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opencity/security/opencity-domain-security.yml
summary_line: TLSv1.3
tags:
- Magazine
- Publishing
- Urban
- Culture
- Community
---
