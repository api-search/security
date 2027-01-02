---
api_specs:
- filename: apification-com-account-api-openapi.yml
  format: yaml
  label: Apification Account API
  slug: apification-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-account-api-openapi.yml
- filename: apification-com-ai-api-openapi.yml
  format: yaml
  label: Apification AI API
  slug: apification-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-ai-api-openapi.yml
- filename: apification-com-auth-api-openapi.yml
  format: yaml
  label: Apification Auth API
  slug: apification-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-auth-api-openapi.yml
- filename: apification-com-billing-api-openapi.yml
  format: yaml
  label: Apification Billing API
  slug: apification-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-billing-api-openapi.yml
- filename: apification-com-cloud-api-openapi.yml
  format: yaml
  label: Apification Cloud API
  slug: apification-com-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-cloud-api-openapi.yml
- filename: apification-com-file-transformer-api-openapi.yml
  format: yaml
  label: Apification File Transformer API
  slug: apification-com-file-transformer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-file-transformer-api-openapi.yml
- filename: apification-com-folders-api-openapi.yml
  format: yaml
  label: Apification Folders API
  slug: apification-com-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-folders-api-openapi.yml
- filename: apification-com-interactive-services-api-openapi.yml
  format: yaml
  label: Apification Interactive services API
  slug: apification-com-interactive-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-interactive-services-api-openapi.yml
- filename: apification-com-marketplace-api-openapi.yml
  format: yaml
  label: Apification Marketplace API
  slug: apification-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-marketplace-api-openapi.yml
- filename: apification-com-users-api-openapi.yml
  format: yaml
  label: Apification Users API
  slug: apification-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-users-api-openapi.yml
- filename: apification-com-webhooks-api-openapi.yml
  format: yaml
  label: Apification Webhooks API
  slug: apification-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apification.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 14:48:38 2027 GMT
  host: www.apification.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Apification Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apification, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apification
provider_slug: apification-com
slug: apification-com-domain-security
source_filename: apification-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apification.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 14:48:38 2027 GMT\n  hsts: false\ndomains:\n- domain: apification.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apification-com/security/apification-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cloud
- Automation
- Digital Services
---
