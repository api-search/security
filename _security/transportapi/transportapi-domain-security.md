---
api_specs:
- filename: transportapi-bus-information-api-openapi.yml
  format: yaml
  label: TransportAPI Bus Information API
  slug: transportapi-bus-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transportapi/openapi/transportapi-bus-information-api-openapi.yml
- filename: transportapi-journey-planner-api-openapi.yml
  format: yaml
  label: TransportAPI Journey Planner API
  slug: transportapi-journey-planner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transportapi/openapi/transportapi-journey-planner-api-openapi.yml
- filename: transportapi-places-api-openapi.yml
  format: yaml
  label: TransportAPI Places API
  slug: transportapi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transportapi/openapi/transportapi-places-api-openapi.yml
- filename: transportapi-rail-information-api-openapi.yml
  format: yaml
  label: TransportAPI Rail Information API
  slug: transportapi-rail-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transportapi/openapi/transportapi-rail-information-api-openapi.yml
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
  domain: transportapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 28 01:50:47 2027 GMT
  host: www.transportapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 12:31:54 2027 GMT
  host: developer.transportapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 20 03:15:52 2027 GMT
  host: transportapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TransportAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TransportAPI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: TransportAPI
provider_slug: transportapi
slug: transportapi-domain-security
source_filename: transportapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.transportapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 01:50:47 2027 GMT\n  hsts: false\n- host: developer.transportapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 12:31:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: transportapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 03:15:52 2027 GMT\n  hsts: false\ndomains:\n- domain: transportapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/transportapi/security/transportapi-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Public Transit
- Transport
- United Kingdom
- Real-Time
- Journey Planning
- Bus
- Rail
---
