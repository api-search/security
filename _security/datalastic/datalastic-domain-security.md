---
api_specs:
- filename: datalastic-historical-api-openapi.yml
  format: yaml
  label: Datalastic Historical API
  slug: datalastic-historical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datalastic/openapi/datalastic-historical-api-openapi.yml
- filename: datalastic-live-tracking-api-openapi.yml
  format: yaml
  label: Datalastic Live Tracking API
  slug: datalastic-live-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datalastic/openapi/datalastic-live-tracking-api-openapi.yml
- filename: datalastic-ports-api-openapi.yml
  format: yaml
  label: Datalastic Ports API
  slug: datalastic-ports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datalastic/openapi/datalastic-ports-api-openapi.yml
- filename: datalastic-reports-and-usage-api-openapi.yml
  format: yaml
  label: Datalastic Reports and Usage API
  slug: datalastic-reports-and-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datalastic/openapi/datalastic-reports-and-usage-api-openapi.yml
- filename: datalastic-vessel-data-api-openapi.yml
  format: yaml
  label: Datalastic Vessel Data API
  slug: datalastic-vessel-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datalastic/openapi/datalastic-vessel-data-api-openapi.yml
- filename: datalastic-zone-traffic-api-openapi.yml
  format: yaml
  label: Datalastic Zone Traffic API
  slug: datalastic-zone-traffic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datalastic/openapi/datalastic-zone-traffic-api-openapi.yml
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
  domain: datalastic.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
hosts:
- cert_expires: Feb 19 15:19:50 2027 GMT
  host: datalastic.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 18:49:58 2027 GMT
  host: api.datalastic.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Datalastic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Datalastic, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Datalastic
provider_slug: datalastic
slug: datalastic-domain-security
source_filename: datalastic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: datalastic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 15:19:50 2027 GMT\n  hsts: false\n- host: api.datalastic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 18:49:58 2027 GMT\n  hsts: false\ndomains:\n- domain: datalastic.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datalastic/security/datalastic-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Vessel Tracking
- Maritime
- AIS
- Ships
- Ports
- Shipping
---
