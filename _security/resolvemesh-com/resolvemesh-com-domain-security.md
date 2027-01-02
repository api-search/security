---
api_specs:
- filename: resolvemesh-com-billing-api-openapi.yml
  format: yaml
  label: ResolveMesh Billing API
  slug: resolvemesh-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvemesh-com/openapi/resolvemesh-com-billing-api-openapi.yml
- filename: resolvemesh-com-compatibility-intelligence-api-openapi.yml
  format: yaml
  label: ResolveMesh Compatibility intelligence API
  slug: resolvemesh-com-compatibility-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvemesh-com/openapi/resolvemesh-com-compatibility-intelligence-api-openapi.yml
- filename: resolvemesh-com-demand-intelligence-api-openapi.yml
  format: yaml
  label: ResolveMesh Demand intelligence API
  slug: resolvemesh-com-demand-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvemesh-com/openapi/resolvemesh-com-demand-intelligence-api-openapi.yml
- filename: resolvemesh-com-operations-api-openapi.yml
  format: yaml
  label: ResolveMesh Operations API
  slug: resolvemesh-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvemesh-com/openapi/resolvemesh-com-operations-api-openapi.yml
- filename: resolvemesh-com-resolution-api-openapi.yml
  format: yaml
  label: ResolveMesh Resolution API
  slug: resolvemesh-com-resolution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvemesh-com/openapi/resolvemesh-com-resolution-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: resolvemesh.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 15:03:40 2027 GMT
  host: resolvemesh.com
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
name: ResolveMesh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ResolveMesh, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: ResolveMesh
provider_slug: resolvemesh-com
slug: resolvemesh-com-domain-security
source_filename: resolvemesh-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: resolvemesh.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 15:03:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: resolvemesh.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/resolvemesh-com/security/resolvemesh-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Capability Routing
- Integration
- Compatibility
- Open Source
---
