---
api_specs:
- filename: trackingmore-air-waybills-api-openapi.yml
  format: yaml
  label: TrackingMore Air Waybills API
  slug: trackingmore-air-waybills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackingmore/openapi/trackingmore-air-waybills-api-openapi.yml
- filename: trackingmore-couriers-api-openapi.yml
  format: yaml
  label: TrackingMore Couriers API
  slug: trackingmore-couriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackingmore/openapi/trackingmore-couriers-api-openapi.yml
- filename: trackingmore-trackings-api-openapi.yml
  format: yaml
  label: TrackingMore Trackings API
  slug: trackingmore-trackings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackingmore/openapi/trackingmore-trackings-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - www.trackingmore.com.cdn.cloudflare.net.
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: trackingmore.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 12 23:59:59 2027 GMT
  host: www.trackingmore.com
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
- cert_expires: Feb 20 04:50:31 2027 GMT
  host: api.trackingmore.com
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
name: TrackingMore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TrackingMore, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: TrackingMore
provider_slug: trackingmore
slug: trackingmore-domain-security
source_filename: trackingmore-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trackingmore.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 23:59:59 2027 GMT\n  hsts: false\n- host: api.trackingmore.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 04:50:31 2027 GMT\n  hsts: false\ndomains:\n- domain: trackingmore.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - www.trackingmore.com.cdn.cloudflare.net.\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trackingmore/security/trackingmore-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Logistics
- Shipping
- Tracking
- Parcel
- Webhook
- E-Commerce
---
