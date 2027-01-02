---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: careweather.com
  spf: true
hosts:
- cert_expires: Feb 13 16:23:57 2027 GMT
  host: www.careweather.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Care Weather Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Care Weather, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Care Weather
provider_slug: care-weather
slug: care-weather-domain-security
source_filename: care-weather-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.careweather.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 16:23:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: careweather.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/care-weather/security/care-weather-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Satellite
- Weather Forecasting
- Disaster Warning
- Ocean Wind Observation
---
