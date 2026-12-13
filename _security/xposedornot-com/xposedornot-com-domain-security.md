---
api_specs:
- filename: xposedornot-com-analytics-api-openapi.yml
  format: yaml
  label: XposedOrNot Analytics API
  slug: xposedornot-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xposedornot-com/openapi/xposedornot-com-analytics-api-openapi.yml
- filename: xposedornot-com-breaches-api-openapi.yml
  format: yaml
  label: XposedOrNot Breaches API
  slug: xposedornot-com-breaches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xposedornot-com/openapi/xposedornot-com-breaches-api-openapi.yml
- filename: xposedornot-com-domain-breaches-api-openapi.yml
  format: yaml
  label: XposedOrNot Domain Breaches API
  slug: xposedornot-com-domain-breaches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xposedornot-com/openapi/xposedornot-com-domain-breaches-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: xposedornot.com
  spf: true
hosts:
- cert_expires: Jan 10 17:46:48 2027 GMT
  host: xposedornot.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: XposedOrNot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for XposedOrNot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: XposedOrNot
provider_slug: xposedornot-com
slug: xposedornot-com-domain-security
source_filename: xposedornot-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xposedornot.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 17:46:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: xposedornot.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xposedornot-com/security/xposedornot-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Data Breaches
- Email Security
- Password Leak
- Domain Monitoring
- Threat Intelligence
- Open Source
---
