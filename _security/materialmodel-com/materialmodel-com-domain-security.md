---
api_specs:
- filename: materialmodel-com-claims-api-openapi.yml
  format: yaml
  label: Material Model Claims API
  slug: materialmodel-com-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/materialmodel-com/openapi/materialmodel-com-claims-api-openapi.yml
- filename: materialmodel-com-content-api-openapi.yml
  format: yaml
  label: Material Model Content API
  slug: materialmodel-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/materialmodel-com/openapi/materialmodel-com-content-api-openapi.yml
- filename: materialmodel-com-credentials-api-openapi.yml
  format: yaml
  label: Material Model Credentials API
  slug: materialmodel-com-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/materialmodel-com/openapi/materialmodel-com-credentials-api-openapi.yml
- filename: materialmodel-com-direct-messages-api-openapi.yml
  format: yaml
  label: Material Model Direct messages API
  slug: materialmodel-com-direct-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/materialmodel-com/openapi/materialmodel-com-direct-messages-api-openapi.yml
- filename: materialmodel-com-discovery-api-openapi.yml
  format: yaml
  label: Material Model Discovery API
  slug: materialmodel-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/materialmodel-com/openapi/materialmodel-com-discovery-api-openapi.yml
- filename: materialmodel-com-get-only-mirrors-api-openapi.yml
  format: yaml
  label: Material Model GET-only mirrors API
  slug: materialmodel-com-get-only-mirrors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/materialmodel-com/openapi/materialmodel-com-get-only-mirrors-api-openapi.yml
- filename: materialmodel-com-identity-api-openapi.yml
  format: yaml
  label: Material Model Identity API
  slug: materialmodel-com-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/materialmodel-com/openapi/materialmodel-com-identity-api-openapi.yml
- filename: materialmodel-com-notifications-api-openapi.yml
  format: yaml
  label: Material Model Notifications API
  slug: materialmodel-com-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/materialmodel-com/openapi/materialmodel-com-notifications-api-openapi.yml
- filename: materialmodel-com-safety-api-openapi.yml
  format: yaml
  label: Material Model Safety API
  slug: materialmodel-com-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/materialmodel-com/openapi/materialmodel-com-safety-api-openapi.yml
- filename: materialmodel-com-spaces-api-openapi.yml
  format: yaml
  label: Material Model Spaces API
  slug: materialmodel-com-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/materialmodel-com/openapi/materialmodel-com-spaces-api-openapi.yml
- filename: materialmodel-com-updates-api-openapi.yml
  format: yaml
  label: Material Model Updates API
  slug: materialmodel-com-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/materialmodel-com/openapi/materialmodel-com-updates-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: materialmodel.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 21:21:28 2027 GMT
  host: materialmodel.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 21:21:28 2027 GMT
  host: api.materialmodel.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Material Model Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Material Model, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Material Model
provider_slug: materialmodel-com
slug: materialmodel-com-domain-security
source_filename: materialmodel-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: materialmodel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 21:21:28 2027 GMT\n  hsts: false\n- host: api.materialmodel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 21:21:28 2027 GMT\n  hsts: false\ndomains:\n- domain: materialmodel.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/materialmodel-com/security/materialmodel-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Collaboration
- Platform
- Agents
- Community
- Company
---
