---
api_specs:
- filename: cargosmart-bookings-api-openapi.yml
  format: yaml
  label: CargoSmart Bookings API
  slug: cargosmart-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargosmart/openapi/cargosmart-bookings-api-openapi.yml
- filename: cargosmart-containers-api-openapi.yml
  format: yaml
  label: CargoSmart Containers API
  slug: cargosmart-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargosmart/openapi/cargosmart-containers-api-openapi.yml
- filename: cargosmart-documents-api-openapi.yml
  format: yaml
  label: CargoSmart Documents API
  slug: cargosmart-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargosmart/openapi/cargosmart-documents-api-openapi.yml
- filename: cargosmart-shipments-api-openapi.yml
  format: yaml
  label: CargoSmart Shipments API
  slug: cargosmart-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargosmart/openapi/cargosmart-shipments-api-openapi.yml
- filename: cargosmart-vessels-api-openapi.yml
  format: yaml
  label: CargoSmart Vessels API
  slug: cargosmart-vessels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargosmart/openapi/cargosmart-vessels-api-openapi.yml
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
  domain: cargosmart.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jun 20 22:00:04 2027 GMT
  host: www.cargosmart.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun 20 22:00:04 2027 GMT
  host: api.cargosmart.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CargoSmart Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CargoSmart, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CargoSmart
provider_slug: cargosmart
slug: cargosmart-domain-security
source_filename: cargosmart-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cargosmart.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 20 22:00:04 2027 GMT\n  hsts: false\n- host: api.cargosmart.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 22:00:04 2027 GMT\n  hsts: null\ndomains:\n- domain: cargosmart.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cargosmart/security/cargosmart-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Booking
- Containers
- GSBN
- IQAX
- Logistics
- Maritime
- Ocean Freight
- Schedule
- Shipping
- Supply Chain
- Tracking
- Visibility
- Vessel
---
