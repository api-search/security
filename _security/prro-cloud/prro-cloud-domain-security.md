---
api_specs:
- filename: prro-cloud-billing-api-openapi.yml
  format: yaml
  label: prro-cloud Billing API
  slug: prro-cloud-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prro-cloud/openapi/prro-cloud-billing-api-openapi.yml
- filename: prro-cloud-fiscal-api-openapi.yml
  format: yaml
  label: prro-cloud Fiscal API
  slug: prro-cloud-fiscal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prro-cloud/openapi/prro-cloud-fiscal-api-openapi.yml
- filename: prro-cloud-system-api-openapi.yml
  format: yaml
  label: prro-cloud System API
  slug: prro-cloud-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prro-cloud/openapi/prro-cloud-system-api-openapi.yml
- filename: prro-cloud-webhooks-api-openapi.yml
  format: yaml
  label: prro-cloud Webhooks API
  slug: prro-cloud-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prro-cloud/openapi/prro-cloud-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: prro.cloud
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 07:18:51 2027 GMT
  host: prro.cloud
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: prro-cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for prro-cloud, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: prro-cloud
provider_slug: prro-cloud
slug: prro-cloud-domain-security
source_filename: prro-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prro.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 07:18:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: prro.cloud\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prro-cloud/security/prro-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Payments
- Fiscal
- Ukraine
---
