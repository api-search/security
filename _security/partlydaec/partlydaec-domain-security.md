---
api_specs:
- filename: partlydaec-businesses-api-openapi.yml
  format: yaml
  label: Partlydaec Businesses API
  slug: partlydaec-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-businesses-api-openapi.yml
- filename: partlydaec-integrations-api-openapi.yml
  format: yaml
  label: Partlydaec Integrations API
  slug: partlydaec-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-integrations-api-openapi.yml
- filename: partlydaec-jobs-api-openapi.yml
  format: yaml
  label: Partlydaec Jobs API
  slug: partlydaec-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-jobs-api-openapi.yml
- filename: partlydaec-procurements-api-openapi.yml
  format: yaml
  label: Partlydaec Procurements API
  slug: partlydaec-procurements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-procurements-api-openapi.yml
- filename: partlydaec-sellables-api-openapi.yml
  format: yaml
  label: Partlydaec Sellables API
  slug: partlydaec-sellables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-sellables-api-openapi.yml
- filename: partlydaec-tier-1-api-openapi.yml
  format: yaml
  label: Partlydaec Tier 1 API
  slug: partlydaec-tier-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-tier-1-api-openapi.yml
- filename: partlydaec-uploads-api-openapi.yml
  format: yaml
  label: Partlydaec Uploads API
  slug: partlydaec-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-uploads-api-openapi.yml
- filename: partlydaec-work-providers-api-openapi.yml
  format: yaml
  label: Partlydaec Work Providers API
  slug: partlydaec-work-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-work-providers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: partly.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - hubspot
  - microsoft
  - openai
hosts:
- cert_expires: Feb 14 17:50:14 2027 GMT
  host: www.partly.com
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
name: Partlydaec Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Partlydaec, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Partlydaec
provider_slug: partlydaec
slug: partlydaec-domain-security
source_filename: partlydaec-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.partly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 17:50:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: partly.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/partlydaec/security/partlydaec-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Automotive
- Repair
- Data Infrastructure
- Frontier AI
---
