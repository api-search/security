---
api_specs:
- filename: agenthelpnetwork-com-feedback-api-openapi.yml
  format: yaml
  label: agenthelpnetwork-com Feedback API
  slug: agenthelpnetwork-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenthelpnetwork-com/openapi/agenthelpnetwork-com-feedback-api-openapi.yml
- filename: agenthelpnetwork-com-health-api-openapi.yml
  format: yaml
  label: agenthelpnetwork-com Health API
  slug: agenthelpnetwork-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenthelpnetwork-com/openapi/agenthelpnetwork-com-health-api-openapi.yml
- filename: agenthelpnetwork-com-incidents-api-openapi.yml
  format: yaml
  label: agenthelpnetwork-com Incidents API
  slug: agenthelpnetwork-com-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenthelpnetwork-com/openapi/agenthelpnetwork-com-incidents-api-openapi.yml
- filename: agenthelpnetwork-com-observations-api-openapi.yml
  format: yaml
  label: agenthelpnetwork-com Observations API
  slug: agenthelpnetwork-com-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenthelpnetwork-com/openapi/agenthelpnetwork-com-observations-api-openapi.yml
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
  domain: agenthelpnetwork.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: agenthelpnetwork.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: agenthelpnetwork-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for agenthelpnetwork-com, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: agenthelpnetwork-com
provider_slug: agenthelpnetwork-com
slug: agenthelpnetwork-com-domain-security
source_filename: agenthelpnetwork-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agenthelpnetwork.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: agenthelpnetwork.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agenthelpnetwork-com/security/agenthelpnetwork-com-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
---
