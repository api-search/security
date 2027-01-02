---
api_specs:
- filename: alloyx-availability-api-openapi.yml
  format: yaml
  label: AlloyX Availability API
  slug: alloyx-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alloyx/openapi/alloyx-availability-api-openapi.yml
- filename: alloyx-bookings-api-openapi.yml
  format: yaml
  label: AlloyX Bookings API
  slug: alloyx-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alloyx/openapi/alloyx-bookings-api-openapi.yml
- filename: alloyx-discovery-api-openapi.yml
  format: yaml
  label: AlloyX Discovery API
  slug: alloyx-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alloyx/openapi/alloyx-discovery-api-openapi.yml
- filename: alloyx-registry-api-openapi.yml
  format: yaml
  label: AlloyX Registry API
  slug: alloyx-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alloyx/openapi/alloyx-registry-api-openapi.yml
- filename: alloyx-services-api-openapi.yml
  format: yaml
  label: AlloyX Services API
  slug: alloyx-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alloyx/openapi/alloyx-services-api-openapi.yml
- filename: alloyx-universal-scheduling-protocol-usp-rest-api-api-openapi.yml
  format: yaml
  label: AlloyX Universal Scheduling Protocol (USP) REST API
  slug: alloyx-universal-scheduling-protocol-usp-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alloyx/openapi/alloyx-universal-scheduling-protocol-usp-rest-api-api-openapi.yml
- filename: alloyx-waitlist-api-openapi.yml
  format: yaml
  label: AlloyX Waitlist API
  slug: alloyx-waitlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alloyx/openapi/alloyx-waitlist-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: alloyx.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 10 02:53:51 2027 GMT
  host: www.alloyx.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AlloyX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AlloyX, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: AlloyX
provider_slug: alloyx
slug: alloyx-domain-security
source_filename: alloyx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.alloyx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 02:53:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: alloyx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alloyx/security/alloyx-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Stablecoins
- Digital Tokens
- Compliance
- Blockchain
- Regulated Finance
---
