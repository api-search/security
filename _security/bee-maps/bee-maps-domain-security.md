---
api_specs:
- filename: bee-maps-account-api-openapi.yml
  format: yaml
  label: Bee Maps Account API
  slug: bee-maps-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bee-maps/openapi/bee-maps-account-api-openapi.yml
- filename: bee-maps-ai-events-api-openapi.yml
  format: yaml
  label: Bee Maps AI Events API
  slug: bee-maps-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bee-maps/openapi/bee-maps-ai-events-api-openapi.yml
- filename: bee-maps-bursts-api-openapi.yml
  format: yaml
  label: Bee Maps Bursts API
  slug: bee-maps-bursts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bee-maps/openapi/bee-maps-bursts-api-openapi.yml
- filename: bee-maps-devices-api-openapi.yml
  format: yaml
  label: Bee Maps Devices API
  slug: bee-maps-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bee-maps/openapi/bee-maps-devices-api-openapi.yml
- filename: bee-maps-imagery-api-openapi.yml
  format: yaml
  label: Bee Maps Imagery API
  slug: bee-maps-imagery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bee-maps/openapi/bee-maps-imagery-api-openapi.yml
- filename: bee-maps-map-features-api-openapi.yml
  format: yaml
  label: Bee Maps Map Features API
  slug: bee-maps-map-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bee-maps/openapi/bee-maps-map-features-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nasdaqprivatemarket.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: beemaps.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 08:27:28 2027 GMT
  host: www.nasdaqprivatemarket.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 12:33:39 2027 GMT
  host: beemaps.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Bee Maps Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bee Maps, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bee Maps
provider_slug: bee-maps
slug: bee-maps-domain-security
source_filename: bee-maps-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nasdaqprivatemarket.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 08:27:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: beemaps.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 12:33:39 2027 GMT\n  hsts: false\ndomains:\n- domain: nasdaqprivatemarket.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: beemaps.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bee-maps/security/bee-maps-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Mapping
- GIS
- Location
- Data
---
