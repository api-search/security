---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: screenverb.com
  spf: true
hosts:
- cert_expires: Jan 27 12:58:39 2027 GMT
  host: screenverb.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ScreenVerb Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ScreenVerb, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ScreenVerb
provider_slug: screenverb-com
slug: screenverb-com-domain-security
source_filename: screenverb-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: screenverb.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 12:58:39 2027 GMT\n  hsts: false\ndomains:\n- domain: screenverb.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/screenverb-com/security/screenverb-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Screenshots
- macOS
- iOS
- Productivity
---
