---
api_specs:
- filename: trimble-agriculture-boundaries-api-openapi.yml
  format: yaml
  label: Trimble Agriculture Boundaries API
  slug: trimble-agriculture-boundaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trimble-agriculture/openapi/trimble-agriculture-boundaries-api-openapi.yml
- filename: trimble-agriculture-crop-zones-api-openapi.yml
  format: yaml
  label: Trimble Agriculture Crop Zones API
  slug: trimble-agriculture-crop-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trimble-agriculture/openapi/trimble-agriculture-crop-zones-api-openapi.yml
- filename: trimble-agriculture-equipment-activities-api-openapi.yml
  format: yaml
  label: Trimble Agriculture Equipment Activities API
  slug: trimble-agriculture-equipment-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trimble-agriculture/openapi/trimble-agriculture-equipment-activities-api-openapi.yml
- filename: trimble-agriculture-farms-api-openapi.yml
  format: yaml
  label: Trimble Agriculture Farms API
  slug: trimble-agriculture-farms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trimble-agriculture/openapi/trimble-agriculture-farms-api-openapi.yml
- filename: trimble-agriculture-fields-api-openapi.yml
  format: yaml
  label: Trimble Agriculture Fields API
  slug: trimble-agriculture-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trimble-agriculture/openapi/trimble-agriculture-fields-api-openapi.yml
- filename: trimble-agriculture-imagery-api-openapi.yml
  format: yaml
  label: Trimble Agriculture Imagery API
  slug: trimble-agriculture-imagery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trimble-agriculture/openapi/trimble-agriculture-imagery-api-openapi.yml
- filename: trimble-agriculture-materials-api-openapi.yml
  format: yaml
  label: Trimble Agriculture Materials API
  slug: trimble-agriculture-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trimble-agriculture/openapi/trimble-agriculture-materials-api-openapi.yml
- filename: trimble-agriculture-organizations-api-openapi.yml
  format: yaml
  label: Trimble Agriculture Organizations API
  slug: trimble-agriculture-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trimble-agriculture/openapi/trimble-agriculture-organizations-api-openapi.yml
- filename: trimble-agriculture-prescriptions-api-openapi.yml
  format: yaml
  label: Trimble Agriculture Prescriptions API
  slug: trimble-agriculture-prescriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trimble-agriculture/openapi/trimble-agriculture-prescriptions-api-openapi.yml
- filename: trimble-agriculture-work-orders-api-openapi.yml
  format: yaml
  label: Trimble Agriculture Work Orders API
  slug: trimble-agriculture-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trimble-agriculture/openapi/trimble-agriculture-work-orders-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trimble.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - google
  - notion
  - postman
  - twilio
hosts:
- cert_expires: Feb 25 18:14:16 2027 GMT
  host: agriculture.trimble.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 14 23:59:59 2027 GMT
  host: agdeveloper.trimble.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: cloud.api.trimble.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Trimble Agriculture Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trimble Agriculture, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Trimble Agriculture
provider_slug: trimble-agriculture
slug: trimble-agriculture-domain-security
source_filename: trimble-agriculture-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agriculture.trimble.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 18:14:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: agdeveloper.trimble.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 14 23:59:59 2027 GMT\n  hsts: null\n- host: cloud.api.trimble.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: trimble.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - google\n  - notion\n  - postman\n\
  \  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trimble-agriculture/security/trimble-agriculture-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agriculture
- Farming
- IoT
- Precision Agriculture
- Field Management
- Prescriptions
- Telematics
- AgTech
---
