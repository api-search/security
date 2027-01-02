---
api_specs:
- filename: tripgic-activity-api-openapi.yml
  format: yaml
  label: Tripgic Activity API
  slug: tripgic-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgic/openapi/tripgic-activity-api-openapi.yml
- filename: tripgic-esim-api-openapi.yml
  format: yaml
  label: Tripgic Esim API
  slug: tripgic-esim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgic/openapi/tripgic-esim-api-openapi.yml
- filename: tripgic-flight-api-openapi.yml
  format: yaml
  label: Tripgic Flight API
  slug: tripgic-flight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgic/openapi/tripgic-flight-api-openapi.yml
- filename: tripgic-hotel-api-openapi.yml
  format: yaml
  label: Tripgic Hotel API
  slug: tripgic-hotel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgic/openapi/tripgic-hotel-api-openapi.yml
- filename: tripgic-service-tour-api-openapi.yml
  format: yaml
  label: Tripgic Service Tour API
  slug: tripgic-service-tour-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgic/openapi/tripgic-service-tour-api-openapi.yml
- filename: tripgic-train-api-openapi.yml
  format: yaml
  label: Tripgic Train API
  slug: tripgic-train-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgic/openapi/tripgic-train-api-openapi.yml
- filename: tripgic-transfer-api-openapi.yml
  format: yaml
  label: Tripgic Transfer API
  slug: tripgic-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgic/openapi/tripgic-transfer-api-openapi.yml
- filename: tripgic-visa-api-openapi.yml
  format: yaml
  label: Tripgic Visa API
  slug: tripgic-visa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgic/openapi/tripgic-visa-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tripgic.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
hosts:
- cert_expires: Feb 21 05:11:43 2027 GMT
  host: www.tripgic.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tripgic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tripgic, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tripgic
provider_slug: tripgic
slug: tripgic-domain-security
source_filename: tripgic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tripgic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 05:11:43 2027 GMT\n  hsts: null\ndomains:\n- domain: tripgic.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tripgic/security/tripgic-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Travel
- Booking
- Aggregator
---
