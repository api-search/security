---
api_specs:
- filename: hivemapper-account-api-openapi.yml
  format: yaml
  label: Hivemapper Account API
  slug: hivemapper-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivemapper/openapi/hivemapper-account-api-openapi.yml
- filename: hivemapper-ai-events-api-openapi.yml
  format: yaml
  label: Hivemapper AI Events API
  slug: hivemapper-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivemapper/openapi/hivemapper-ai-events-api-openapi.yml
- filename: hivemapper-bursts-api-openapi.yml
  format: yaml
  label: Hivemapper Bursts API
  slug: hivemapper-bursts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivemapper/openapi/hivemapper-bursts-api-openapi.yml
- filename: hivemapper-imagery-api-openapi.yml
  format: yaml
  label: Hivemapper Imagery API
  slug: hivemapper-imagery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivemapper/openapi/hivemapper-imagery-api-openapi.yml
- filename: hivemapper-map-features-api-openapi.yml
  format: yaml
  label: Hivemapper Map Features API
  slug: hivemapper-map-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivemapper/openapi/hivemapper-map-features-api-openapi.yml
- filename: hivemapper-devices-api-openapi.yml
  format: yaml
  label: Hivemapper Devices API
  slug: hivemapper-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivemapper/openapi/hivemapper-devices-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: hivemapper.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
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
- cert_expires: Mar  3 11:25:43 2027 GMT
  host: hivemapper.com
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
- cert_expires: Jan 24 12:33:39 2027 GMT
  host: docs.beemaps.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hivemapper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hivemapper, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Hivemapper
provider_slug: hivemapper
slug: hivemapper-domain-security
source_filename: hivemapper-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hivemapper.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 11:25:43 2027 GMT\n  hsts: false\n- host: docs.beemaps.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 12:33:39 2027 GMT\n  hsts: false\n- host: beemaps.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 12:33:39 2027 GMT\n  hsts: false\ndomains:\n- domain: hivemapper.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: beemaps.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hivemapper/security/hivemapper-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Logistics
- Mapping
- Geospatial
- Imagery
- Location
- Street View
- Mobility
- Machine Learning
- Web3
---
