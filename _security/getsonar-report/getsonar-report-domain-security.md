---
api_specs:
- filename: getsonar-report-agents-api-openapi.yml
  format: yaml
  label: SONAR KYB Agents API
  slug: getsonar-report-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsonar-report/openapi/getsonar-report-agents-api-openapi.yml
- filename: getsonar-report-auth-api-openapi.yml
  format: yaml
  label: SONAR KYB Auth API
  slug: getsonar-report-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsonar-report/openapi/getsonar-report-auth-api-openapi.yml
- filename: getsonar-report-companies-api-openapi.yml
  format: yaml
  label: SONAR KYB Companies API
  slug: getsonar-report-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsonar-report/openapi/getsonar-report-companies-api-openapi.yml
- filename: getsonar-report-meta-api-openapi.yml
  format: yaml
  label: SONAR KYB Meta API
  slug: getsonar-report-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsonar-report/openapi/getsonar-report-meta-api-openapi.yml
- filename: getsonar-report-usage-api-openapi.yml
  format: yaml
  label: SONAR KYB Usage API
  slug: getsonar-report-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsonar-report/openapi/getsonar-report-usage-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: true
  domain: getsonar.report
  spf: true
hosts:
- cert_expires: Feb 28 03:38:21 2027 GMT
  host: getsonar.report
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SONAR KYB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SONAR KYB, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: SONAR KYB
provider_slug: getsonar-report
slug: getsonar-report-domain-security
source_filename: getsonar-report-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getsonar.report\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 03:38:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: getsonar.report\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getsonar-report/security/getsonar-report-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- KYB
- Compliance
- Due Diligence
---
