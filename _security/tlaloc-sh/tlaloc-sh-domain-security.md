---
api_specs:
- filename: tlaloc-sh-cep-api-openapi.yml
  format: yaml
  label: Tlaloc CEP API
  slug: tlaloc-sh-cep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-cep-api-openapi.yml
- filename: tlaloc-sh-cfdi-api-openapi.yml
  format: yaml
  label: Tlaloc CFDI API
  slug: tlaloc-sh-cfdi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-cfdi-api-openapi.yml
- filename: tlaloc-sh-curp-api-openapi.yml
  format: yaml
  label: Tlaloc CURP API
  slug: tlaloc-sh-curp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-curp-api-openapi.yml
- filename: tlaloc-sh-dof-api-openapi.yml
  format: yaml
  label: Tlaloc DOF API
  slug: tlaloc-sh-dof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-dof-api-openapi.yml
- filename: tlaloc-sh-geo-api-openapi.yml
  format: yaml
  label: Tlaloc Geo API
  slug: tlaloc-sh-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-geo-api-openapi.yml
- filename: tlaloc-sh-healthz-api-openapi.yml
  format: yaml
  label: Tlaloc Healthz API
  slug: tlaloc-sh-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-healthz-api-openapi.yml
- filename: tlaloc-sh-mexico-api-api-openapi.yml
  format: yaml
  label: Tlaloc Mexico API
  slug: tlaloc-sh-mexico-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-mexico-api-api-openapi.yml
- filename: tlaloc-sh-phone-numbers-api-openapi.yml
  format: yaml
  label: Tlaloc Phone Numbers API
  slug: tlaloc-sh-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-phone-numbers-api-openapi.yml
- filename: tlaloc-sh-readyz-api-openapi.yml
  format: yaml
  label: Tlaloc Readyz API
  slug: tlaloc-sh-readyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-readyz-api-openapi.yml
- filename: tlaloc-sh-rfc-api-openapi.yml
  format: yaml
  label: Tlaloc RFC API
  slug: tlaloc-sh-rfc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-rfc-api-openapi.yml
- filename: tlaloc-sh-zip-codes-api-openapi.yml
  format: yaml
  label: Tlaloc ZIP Codes API
  slug: tlaloc-sh-zip-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-zip-codes-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: tlaloc.sh
  spf: true
hosts:
- cert_expires: Jan  5 16:09:59 2027 GMT
  host: tlaloc.sh
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tlaloc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tlaloc, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tlaloc
provider_slug: tlaloc-sh
slug: tlaloc-sh-domain-security
source_filename: tlaloc-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tlaloc.sh\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 16:09:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tlaloc.sh\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tlaloc-sh/security/tlaloc-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data Validation
- Mexico
- Payments
- Services
---
