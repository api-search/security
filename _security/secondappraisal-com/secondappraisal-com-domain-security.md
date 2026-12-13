---
api_specs:
- filename: secondappraisal-com-analytics-api-openapi.yml
  format: yaml
  label: Second Appraisal Analytics API
  slug: secondappraisal-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondappraisal-com/openapi/secondappraisal-com-analytics-api-openapi.yml
- filename: secondappraisal-com-credentials-api-openapi.yml
  format: yaml
  label: Second Appraisal Credentials API
  slug: secondappraisal-com-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondappraisal-com/openapi/secondappraisal-com-credentials-api-openapi.yml
- filename: secondappraisal-com-document-api-openapi.yml
  format: yaml
  label: Second Appraisal Document API
  slug: secondappraisal-com-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondappraisal-com/openapi/secondappraisal-com-document-api-openapi.yml
- filename: secondappraisal-com-events-api-openapi.yml
  format: yaml
  label: Second Appraisal Events API
  slug: secondappraisal-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondappraisal-com/openapi/secondappraisal-com-events-api-openapi.yml
- filename: secondappraisal-com-plans-api-openapi.yml
  format: yaml
  label: Second Appraisal Plans API
  slug: secondappraisal-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondappraisal-com/openapi/secondappraisal-com-plans-api-openapi.yml
- filename: secondappraisal-com-referrals-api-openapi.yml
  format: yaml
  label: Second Appraisal Referrals API
  slug: secondappraisal-com-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondappraisal-com/openapi/secondappraisal-com-referrals-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: secondappraisal.com
  spf: true
hosts:
- cert_expires: Feb  1 03:59:47 2027 GMT
  host: secondappraisal.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Second Appraisal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Second Appraisal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Second Appraisal
provider_slug: secondappraisal-com
slug: secondappraisal-com-domain-security
source_filename: secondappraisal-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: secondappraisal.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 03:59:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: secondappraisal.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/secondappraisal-com/security/secondappraisal-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Vehicle Appraisal
- Auto Claims
- Financial Services
- United States
---
