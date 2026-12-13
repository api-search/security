---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: eyesquad.com
  spf: true
hosts:
- cert_expires: May 20 12:05:07 2027 GMT
  host: eyesquad.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EyeSquad Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EyeSquad, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: EyeSquad
provider_slug: eyesquad
slug: eyesquad-domain-security
source_filename: eyesquad-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eyesquad.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 12:05:07 2027 GMT\n  hsts: false\ndomains:\n- domain: eyesquad.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eyesquad/security/eyesquad-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
