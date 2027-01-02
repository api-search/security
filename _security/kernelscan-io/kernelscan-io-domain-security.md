---
api_specs:
- filename: kernelscan-io-analysis-api-openapi.yml
  format: yaml
  label: KernelScan Analysis API
  slug: kernelscan-io-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-analysis-api-openapi.yml
- filename: kernelscan-io-auth-api-openapi.yml
  format: yaml
  label: KernelScan Auth API
  slug: kernelscan-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-auth-api-openapi.yml
- filename: kernelscan-io-billing-api-openapi.yml
  format: yaml
  label: KernelScan Billing API
  slug: kernelscan-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-billing-api-openapi.yml
- filename: kernelscan-io-cve-candidates-api-openapi.yml
  format: yaml
  label: KernelScan Cve Candidates API
  slug: kernelscan-io-cve-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-cve-candidates-api-openapi.yml
- filename: kernelscan-io-cves-api-openapi.yml
  format: yaml
  label: KernelScan Cves API
  slug: kernelscan-io-cves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-cves-api-openapi.yml
- filename: kernelscan-io-oauth-api-openapi.yml
  format: yaml
  label: KernelScan OAuth API
  slug: kernelscan-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-oauth-api-openapi.yml
- filename: kernelscan-io-products-api-openapi.yml
  format: yaml
  label: KernelScan Products API
  slug: kernelscan-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-products-api-openapi.yml
- filename: kernelscan-io-samples-api-openapi.yml
  format: yaml
  label: KernelScan Samples API
  slug: kernelscan-io-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-samples-api-openapi.yml
- filename: kernelscan-io-security-factors-api-openapi.yml
  format: yaml
  label: KernelScan Security Factors API
  slug: kernelscan-io-security-factors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-security-factors-api-openapi.yml
- filename: kernelscan-io-support-api-openapi.yml
  format: yaml
  label: KernelScan Support API
  slug: kernelscan-io-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-support-api-openapi.yml
- filename: kernelscan-io-teams-api-openapi.yml
  format: yaml
  label: KernelScan Teams API
  slug: kernelscan-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-teams-api-openapi.yml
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
  domain: kernelscan.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 04:13:14 2027 GMT
  host: kernelscan.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: KernelScan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KernelScan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: KernelScan
provider_slug: kernelscan-io
slug: kernelscan-io-domain-security
source_filename: kernelscan-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kernelscan.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 04:13:14 2027 GMT\n  hsts: null\ndomains:\n- domain: kernelscan.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kernelscan-io/security/kernelscan-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Security
- Linux
- CVE
- Artificial Intelligence
- Vulnerabilities
---
