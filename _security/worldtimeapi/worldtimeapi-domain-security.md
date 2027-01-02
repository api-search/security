---
api_specs:
- filename: worldtimeapi-geo-api-openapi.yml
  format: yaml
  label: World Time API Geo API
  slug: worldtimeapi-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldtimeapi/openapi/worldtimeapi-geo-api-openapi.yml
- filename: worldtimeapi-geo-txt-api-openapi.yml
  format: yaml
  label: World Time API Geo.txt API
  slug: worldtimeapi-geo-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldtimeapi/openapi/worldtimeapi-geo-txt-api-openapi.yml
- filename: worldtimeapi-ip-api-openapi.yml
  format: yaml
  label: World Time API Ip API
  slug: worldtimeapi-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldtimeapi/openapi/worldtimeapi-ip-api-openapi.yml
- filename: worldtimeapi-ip-txt-api-openapi.yml
  format: yaml
  label: World Time API Ip.txt API
  slug: worldtimeapi-ip-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldtimeapi/openapi/worldtimeapi-ip-txt-api-openapi.yml
- filename: worldtimeapi-timezone-api-openapi.yml
  format: yaml
  label: World Time API Timezone API
  slug: worldtimeapi-timezone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldtimeapi/openapi/worldtimeapi-timezone-api-openapi.yml
- filename: worldtimeapi-timezone-txt-api-openapi.yml
  format: yaml
  label: World Time API Timezone.txt API
  slug: worldtimeapi-timezone-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldtimeapi/openapi/worldtimeapi-timezone-txt-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: timeapi.world
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 23:12:16 2027 GMT
  host: timeapi.world
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 31 16:29:40 2027 GMT
  host: public.timeapi.world
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: World Time API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for World Time API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: World Time API
provider_slug: worldtimeapi
slug: worldtimeapi-domain-security
source_filename: worldtimeapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: timeapi.world\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:12:16 2027 GMT\n  hsts: false\n- host: public.timeapi.world\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 16:29:40 2027 GMT\n  hsts: null\ndomains:\n- domain: timeapi.world\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/worldtimeapi/security/worldtimeapi-domain-security.yml
summary_line: TLSv1.3
tags:
- Time
- Timezone
- World Time
- UTC
- DST
- Daylight Saving Time
- IP Geolocation
- Unix Epoch
---
