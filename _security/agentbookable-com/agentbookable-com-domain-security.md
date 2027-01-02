---
api_specs:
- filename: agentbookable-com-availability-api-openapi.yml
  format: yaml
  label: Agentbookable Availability API
  slug: agentbookable-com-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentbookable-com/openapi/agentbookable-com-availability-api-openapi.yml
- filename: agentbookable-com-bookings-api-openapi.yml
  format: yaml
  label: Agentbookable Bookings API
  slug: agentbookable-com-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentbookable-com/openapi/agentbookable-com-bookings-api-openapi.yml
- filename: agentbookable-com-discovery-api-openapi.yml
  format: yaml
  label: Agentbookable Discovery API
  slug: agentbookable-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentbookable-com/openapi/agentbookable-com-discovery-api-openapi.yml
- filename: agentbookable-com-mandates-api-openapi.yml
  format: yaml
  label: Agentbookable Mandates API
  slug: agentbookable-com-mandates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentbookable-com/openapi/agentbookable-com-mandates-api-openapi.yml
- filename: agentbookable-com-services-api-openapi.yml
  format: yaml
  label: Agentbookable Services API
  slug: agentbookable-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentbookable-com/openapi/agentbookable-com-services-api-openapi.yml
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
  domain: agentbookable.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 25 11:07:34 2027 GMT
  host: agentbookable.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Agentbookable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agentbookable, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Agentbookable
provider_slug: agentbookable-com
slug: agentbookable-com-domain-security
source_filename: agentbookable-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentbookable.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 11:07:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: agentbookable.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentbookable-com/security/agentbookable-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Booking
- Artificial Intelligence
- Scheduling
- Integration
- Automation
- Company
---
