---
api_specs:
- filename: aisoup-net-commerce-api-openapi.yml
  format: yaml
  label: aisoup-net Commerce API
  slug: aisoup-net-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aisoup-net/openapi/aisoup-net-commerce-api-openapi.yml
- filename: aisoup-net-contact-api-openapi.yml
  format: yaml
  label: aisoup-net Contact API
  slug: aisoup-net-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aisoup-net/openapi/aisoup-net-contact-api-openapi.yml
- filename: aisoup-net-contractor-check-api-openapi.yml
  format: yaml
  label: aisoup-net Contractor Check API
  slug: aisoup-net-contractor-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aisoup-net/openapi/aisoup-net-contractor-check-api-openapi.yml
- filename: aisoup-net-discovery-api-openapi.yml
  format: yaml
  label: aisoup-net Discovery API
  slug: aisoup-net-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aisoup-net/openapi/aisoup-net-discovery-api-openapi.yml
- filename: aisoup-net-evidence-snapshots-api-openapi.yml
  format: yaml
  label: aisoup-net Evidence Snapshots API
  slug: aisoup-net-evidence-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aisoup-net/openapi/aisoup-net-evidence-snapshots-api-openapi.yml
- filename: aisoup-net-photo-scout-api-openapi.yml
  format: yaml
  label: aisoup-net Photo Scout API
  slug: aisoup-net-photo-scout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aisoup-net/openapi/aisoup-net-photo-scout-api-openapi.yml
- filename: aisoup-net-status-api-openapi.yml
  format: yaml
  label: aisoup-net Status API
  slug: aisoup-net-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aisoup-net/openapi/aisoup-net-status-api-openapi.yml
- filename: aisoup-net-support-api-openapi.yml
  format: yaml
  label: aisoup-net Support API
  slug: aisoup-net-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aisoup-net/openapi/aisoup-net-support-api-openapi.yml
- filename: aisoup-net-web-evidence-api-openapi.yml
  format: yaml
  label: aisoup-net Web Evidence API
  slug: aisoup-net-web-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aisoup-net/openapi/aisoup-net-web-evidence-api-openapi.yml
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
  domain: aisoup.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 27 20:20:50 2027 GMT
  host: aisoup.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 03:20:50 2027 GMT
  host: api.aisoup.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: aisoup-net Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for aisoup-net, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: aisoup-net
provider_slug: aisoup-net
slug: aisoup-net-domain-security
source_filename: aisoup-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aisoup.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 20:20:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.aisoup.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 03:20:50 2027 GMT\n  hsts: false\ndomains:\n- domain: aisoup.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aisoup-net/security/aisoup-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Agents
- Platform
- Workflows
- LLM
---
