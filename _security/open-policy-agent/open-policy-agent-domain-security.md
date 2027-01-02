---
api_specs:
- filename: open-policy-agent-compile-api-openapi.yml
  format: yaml
  label: Open Policy Agent Compile API
  slug: open-policy-agent-compile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-policy-agent/openapi/open-policy-agent-compile-api-openapi.yml
- filename: open-policy-agent-config-api-openapi.yml
  format: yaml
  label: Open Policy Agent Config API
  slug: open-policy-agent-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-policy-agent/openapi/open-policy-agent-config-api-openapi.yml
- filename: open-policy-agent-data-api-openapi.yml
  format: yaml
  label: Open Policy Agent Data API
  slug: open-policy-agent-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-policy-agent/openapi/open-policy-agent-data-api-openapi.yml
- filename: open-policy-agent-health-api-openapi.yml
  format: yaml
  label: Open Policy Agent Health API
  slug: open-policy-agent-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-policy-agent/openapi/open-policy-agent-health-api-openapi.yml
- filename: open-policy-agent-policies-api-openapi.yml
  format: yaml
  label: Open Policy Agent Policies API
  slug: open-policy-agent-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-policy-agent/openapi/open-policy-agent-policies-api-openapi.yml
- filename: open-policy-agent-query-api-api-openapi.yml
  format: yaml
  label: Open Policy Agent Query API
  slug: open-policy-agent-query-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-policy-agent/openapi/open-policy-agent-query-api-api-openapi.yml
- filename: open-policy-agent-query-api-openapi.yml
  format: yaml
  label: Open Policy Agent Query API
  slug: open-policy-agent-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-policy-agent/openapi/open-policy-agent-query-api-openapi.yml
- filename: open-policy-agent-status-api-openapi.yml
  format: yaml
  label: Open Policy Agent Status API
  slug: open-policy-agent-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-policy-agent/openapi/open-policy-agent-status-api-openapi.yml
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
  domain: openpolicyagent.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 16 17:37:42 2027 GMT
  host: www.openpolicyagent.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Open Policy Agent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open Policy Agent, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Open Policy Agent
provider_slug: open-policy-agent
slug: open-policy-agent-domain-security
source_filename: open-policy-agent-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openpolicyagent.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 17:37:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: openpolicyagent.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/open-policy-agent/security/open-policy-agent-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Policies
- Standards
---
