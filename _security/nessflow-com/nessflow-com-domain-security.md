---
api_specs:
- filename: nessflow-com-account-api-openapi.yml
  format: yaml
  label: NessFlow Account API
  slug: nessflow-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nessflow-com/openapi/nessflow-com-account-api-openapi.yml
- filename: nessflow-com-campaigns-api-openapi.yml
  format: yaml
  label: NessFlow Campaigns API
  slug: nessflow-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nessflow-com/openapi/nessflow-com-campaigns-api-openapi.yml
- filename: nessflow-com-crawls-api-openapi.yml
  format: yaml
  label: NessFlow Crawls API
  slug: nessflow-com-crawls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nessflow-com/openapi/nessflow-com-crawls-api-openapi.yml
- filename: nessflow-com-exports-api-openapi.yml
  format: yaml
  label: NessFlow Exports API
  slug: nessflow-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nessflow-com/openapi/nessflow-com-exports-api-openapi.yml
- filename: nessflow-com-modules-api-openapi.yml
  format: yaml
  label: NessFlow Modules API
  slug: nessflow-com-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nessflow-com/openapi/nessflow-com-modules-api-openapi.yml
- filename: nessflow-com-projects-api-openapi.yml
  format: yaml
  label: NessFlow Projects API
  slug: nessflow-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nessflow-com/openapi/nessflow-com-projects-api-openapi.yml
- filename: nessflow-com-recommendations-api-openapi.yml
  format: yaml
  label: NessFlow Recommendations API
  slug: nessflow-com-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nessflow-com/openapi/nessflow-com-recommendations-api-openapi.yml
- filename: nessflow-com-webhooks-api-openapi.yml
  format: yaml
  label: NessFlow Webhooks API
  slug: nessflow-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nessflow-com/openapi/nessflow-com-webhooks-api-openapi.yml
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
  domain: nessflow.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 12 21:20:15 2027 GMT
  host: nessflow.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 09:45:18 2027 GMT
  host: api.nessflow.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NessFlow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NessFlow, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: NessFlow
provider_slug: nessflow-com
slug: nessflow-com-domain-security
source_filename: nessflow-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nessflow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 21:20:15 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: api.nessflow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 09:45:18 2027 GMT\n  hsts: null\ndomains:\n- domain: nessflow.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nessflow-com/security/nessflow-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- SEO
- Artificial Intelligence
- Analytics
- Visibility
---
