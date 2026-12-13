---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: weatherthatdoesntsuck.com
  spf: false
hosts:
- cert_expires: Dec 30 14:55:28 2026 GMT
  host: weatherthatdoesntsuck.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Weather That Doesn't Suck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Weather That Doesn''t Suck, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Weather That Doesn't Suck
provider_slug: weatherthatdoesntsuck-com
slug: weatherthatdoesntsuck-com-domain-security
source_filename: weatherthatdoesntsuck-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: weatherthatdoesntsuck.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 14:55:28 2026 GMT\n  hsts: false\ndomains:\n- domain: weatherthatdoesntsuck.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/weatherthatdoesntsuck-com/security/weatherthatdoesntsuck-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Weather
- Forecast
- Free
- No Ads
- Open Data
---
