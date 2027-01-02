---
api_specs:
- filename: track-pod-address-api-openapi.yml
  format: yaml
  label: Track-POD Address API
  slug: track-pod-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/track-pod/openapi/track-pod-address-api-openapi.yml
- filename: track-pod-driver-api-openapi.yml
  format: yaml
  label: Track-POD Driver API
  slug: track-pod-driver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/track-pod/openapi/track-pod-driver-api-openapi.yml
- filename: track-pod-order-api-openapi.yml
  format: yaml
  label: Track-POD Order API
  slug: track-pod-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/track-pod/openapi/track-pod-order-api-openapi.yml
- filename: track-pod-route-api-openapi.yml
  format: yaml
  label: Track-POD Route API
  slug: track-pod-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/track-pod/openapi/track-pod-route-api-openapi.yml
- filename: track-pod-test-api-openapi.yml
  format: yaml
  label: Track-POD Test API
  slug: track-pod-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/track-pod/openapi/track-pod-test-api-openapi.yml
- filename: track-pod-vehicle-api-openapi.yml
  format: yaml
  label: Track-POD Vehicle API
  slug: track-pod-vehicle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/track-pod/openapi/track-pod-vehicle-api-openapi.yml
- filename: track-pod-vehiclecheck-api-openapi.yml
  format: yaml
  label: Track-POD VehicleCheck API
  slug: track-pod-vehiclecheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/track-pod/openapi/track-pod-vehiclecheck-api-openapi.yml
- filename: track-pod-reject-reason-api-openapi.yml
  format: yaml
  label: Track-POD Reject Reason API
  slug: track-pod-reject-reason-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/track-pod/openapi/track-pod-reject-reason-api-openapi.yml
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
  domain: track-pod.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  6 10:39:02 2027 GMT
  host: www.track-pod.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 11 23:59:59 2027 GMT
  host: api.track-pod.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Track-POD Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Track-POD, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Track-POD
provider_slug: track-pod
slug: track-pod-domain-security
source_filename: track-pod-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.track-pod.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 10:39:02 2027 GMT\n  hsts: false\n- host: api.track-pod.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\ndomains:\n- domain: track-pod.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/track-pod/security/track-pod-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Delivery
- Last Mile Delivery
- Logistics
- Proof of Delivery
- Electronic Proof Of Delivery
- EPOD
- Route Planning
- Route Optimization
- Dispatch
- Fleet Management
- Driver Tracking
- Couriers
- Field Service Management
- Transportation
- Shipping
---
