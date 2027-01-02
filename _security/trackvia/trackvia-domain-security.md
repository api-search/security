---
api_specs:
- filename: trackvia-apps-api-openapi.yml
  format: yaml
  label: Trackvia Apps API
  slug: trackvia-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackvia/openapi/trackvia-apps-api-openapi.yml
- filename: trackvia-attachments-api-openapi.yml
  format: yaml
  label: Trackvia Attachments API
  slug: trackvia-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackvia/openapi/trackvia-attachments-api-openapi.yml
- filename: trackvia-files-api-openapi.yml
  format: yaml
  label: Trackvia Files API
  slug: trackvia-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackvia/openapi/trackvia-files-api-openapi.yml
- filename: trackvia-integrations-api-openapi.yml
  format: yaml
  label: Trackvia Integrations API
  slug: trackvia-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackvia/openapi/trackvia-integrations-api-openapi.yml
- filename: trackvia-records-api-openapi.yml
  format: yaml
  label: Trackvia Records API
  slug: trackvia-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackvia/openapi/trackvia-records-api-openapi.yml
- filename: trackvia-users-api-openapi.yml
  format: yaml
  label: Trackvia Users API
  slug: trackvia-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackvia/openapi/trackvia-users-api-openapi.yml
- filename: trackvia-views-api-openapi.yml
  format: yaml
  label: Trackvia Views API
  slug: trackvia-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackvia/openapi/trackvia-views-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: trackvia.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - openai
hosts:
- cert_expires: Apr  9 19:48:53 2027 GMT
  host: trackvia.com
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
name: Trackvia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trackvia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Trackvia
provider_slug: trackvia
slug: trackvia-domain-security
source_filename: trackvia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trackvia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 19:48:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: trackvia.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trackvia/security/trackvia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Low-Code
- field operations software
- Workflow Automation
- Asset Management
- Work Order Management
- safety compliance
- Inventory Control
- Artificial Intelligence
---
