---
api_specs:
- filename: prosp-cc-credits-api-openapi.yml
  format: yaml
  label: Prosp Credits API
  slug: prosp-cc-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-credits-api-openapi.yml
- filename: prosp-cc-discoveries-api-openapi.yml
  format: yaml
  label: Prosp Discoveries API
  slug: prosp-cc-discoveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-discoveries-api-openapi.yml
- filename: prosp-cc-discovery-api-openapi.yml
  format: yaml
  label: Prosp Discovery API
  slug: prosp-cc-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-discovery-api-openapi.yml
- filename: prosp-cc-icps-api-openapi.yml
  format: yaml
  label: Prosp Icps API
  slug: prosp-cc-icps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-icps-api-openapi.yml
- filename: prosp-cc-message-intelligence-api-openapi.yml
  format: yaml
  label: Prosp Message Intelligence API
  slug: prosp-cc-message-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-message-intelligence-api-openapi.yml
- filename: prosp-cc-opportunities-api-openapi.yml
  format: yaml
  label: Prosp Opportunities API
  slug: prosp-cc-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-opportunities-api-openapi.yml
- filename: prosp-cc-prospects-api-openapi.yml
  format: yaml
  label: Prosp Prospects API
  slug: prosp-cc-prospects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-prospects-api-openapi.yml
- filename: prosp-cc-system-api-openapi.yml
  format: yaml
  label: Prosp System API
  slug: prosp-cc-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-system-api-openapi.yml
- filename: prosp-cc-tenant-api-openapi.yml
  format: yaml
  label: Prosp Tenant API
  slug: prosp-cc-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-tenant-api-openapi.yml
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
  domain: prosp.cc
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 19 13:46:47 2027 GMT
  host: prosp.cc
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 10:48:50 2027 GMT
  host: api.prosp.cc
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Prosp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prosp, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Prosp
provider_slug: prosp-cc
slug: prosp-cc-domain-security
source_filename: prosp-cc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prosp.cc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 13:46:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.prosp.cc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 10:48:50 2027 GMT\n  hsts: false\ndomains:\n- domain: prosp.cc\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prosp-cc/security/prosp-cc-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- B2B
- Sales
- Outreach
- Market Research
---
