---
api_specs:
- filename: clarion-call-api-openapi.yml
  format: yaml
  label: Clarion Call API
  slug: clarion-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarion/openapi/clarion-call-api-openapi.yml
- filename: clarion-eligibility-api-openapi.yml
  format: yaml
  label: Clarion Eligibility API
  slug: clarion-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarion/openapi/clarion-eligibility-api-openapi.yml
- filename: clarion-health-api-openapi.yml
  format: yaml
  label: Clarion Health API
  slug: clarion-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarion/openapi/clarion-health-api-openapi.yml
- filename: clarion-patient-api-openapi.yml
  format: yaml
  label: Clarion Patient API
  slug: clarion-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarion/openapi/clarion-patient-api-openapi.yml
- filename: clarion-phone-number-api-openapi.yml
  format: yaml
  label: Clarion Phone Number API
  slug: clarion-phone-number-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarion/openapi/clarion-phone-number-api-openapi.yml
- filename: clarion-sequence-manager-api-openapi.yml
  format: yaml
  label: Clarion Sequence Manager API
  slug: clarion-sequence-manager-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarion/openapi/clarion-sequence-manager-api-openapi.yml
- filename: clarion-tool-api-openapi.yml
  format: yaml
  label: Clarion Tool API
  slug: clarion-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarion/openapi/clarion-tool-api-openapi.yml
- filename: clarion-workflow-api-openapi.yml
  format: yaml
  label: Clarion Workflow API
  slug: clarion-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarion/openapi/clarion-workflow-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: clarionhealth.com
  spf: true
hosts:
- cert_expires: Feb 13 20:06:50 2027 GMT
  host: clarionhealth.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Clarion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clarion, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Clarion
provider_slug: clarion
slug: clarion-domain-security
source_filename: clarion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clarionhealth.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 20:06:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: clarionhealth.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clarion/security/clarion-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Healthcare
- Automation
- Front Office
---
