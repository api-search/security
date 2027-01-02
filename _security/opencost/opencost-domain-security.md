---
api_specs:
- filename: opencost-allocation-api-openapi.yml
  format: yaml
  label: OpenCost Allocation API
  slug: opencost-allocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencost/openapi/opencost-allocation-api-openapi.yml
- filename: opencost-assets-api-openapi.yml
  format: yaml
  label: OpenCost Assets API
  slug: opencost-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencost/openapi/opencost-assets-api-openapi.yml
- filename: opencost-cloudcost-api-openapi.yml
  format: yaml
  label: OpenCost CloudCost API
  slug: opencost-cloudcost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencost/openapi/opencost-cloudcost-api-openapi.yml
- filename: opencost-customcost-api-openapi.yml
  format: yaml
  label: OpenCost CustomCost API
  slug: opencost-customcost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencost/openapi/opencost-customcost-api-openapi.yml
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
  domain: opencost.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  9 10:28:02 2027 GMT
  host: opencost.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 10:28:02 2027 GMT
  host: www.opencost.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenCost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenCost, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: OpenCost
provider_slug: opencost
slug: opencost-domain-security
source_filename: opencost-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opencost.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 10:28:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.opencost.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 10:28:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: opencost.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opencost/security/opencost-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Cloud Cost Management
- CNCF
- FinOps
- Kubernetes
- Observability
---
