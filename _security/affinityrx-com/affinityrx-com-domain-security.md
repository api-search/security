---
api_specs:
- filename: affinityrx-com-account-api-openapi.yml
  format: yaml
  label: AffinityRx Account API
  slug: affinityrx-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinityrx-com/openapi/affinityrx-com-account-api-openapi.yml
- filename: affinityrx-com-feedback-api-openapi.yml
  format: yaml
  label: AffinityRx Feedback API
  slug: affinityrx-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinityrx-com/openapi/affinityrx-com-feedback-api-openapi.yml
- filename: affinityrx-com-medications-api-openapi.yml
  format: yaml
  label: AffinityRx Medications API
  slug: affinityrx-com-medications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinityrx-com/openapi/affinityrx-com-medications-api-openapi.yml
- filename: affinityrx-com-orders-api-openapi.yml
  format: yaml
  label: AffinityRx Orders API
  slug: affinityrx-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinityrx-com/openapi/affinityrx-com-orders-api-openapi.yml
- filename: affinityrx-com-practices-api-openapi.yml
  format: yaml
  label: AffinityRx Practices API
  slug: affinityrx-com-practices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinityrx-com/openapi/affinityrx-com-practices-api-openapi.yml
- filename: affinityrx-com-webhooks-api-openapi.yml
  format: yaml
  label: AffinityRx Webhooks API
  slug: affinityrx-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinityrx-com/openapi/affinityrx-com-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: affinityrx.com
  spf: true
hosts:
- cert_expires: Jan 19 11:56:09 2027 GMT
  host: affinityrx.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AffinityRx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AffinityRx, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AffinityRx
provider_slug: affinityrx-com
slug: affinityrx-com-domain-security
source_filename: affinityrx-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: affinityrx.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 11:56:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: affinityrx.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/affinityrx-com/security/affinityrx-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Pharmacy
- Health
- Compounding
- Telehealth
---
