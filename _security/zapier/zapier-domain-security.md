---
api_specs:
- filename: zapier-accounts-api-openapi.yml
  format: yaml
  label: Zapier Accounts API
  slug: zapier-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zapier/openapi/zapier-accounts-api-openapi.yml
- filename: zapier-actions-api-openapi.yml
  format: yaml
  label: Zapier Actions API
  slug: zapier-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zapier/openapi/zapier-actions-api-openapi.yml
- filename: zapier-apps-api-openapi.yml
  format: yaml
  label: Zapier Apps API
  slug: zapier-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zapier/openapi/zapier-apps-api-openapi.yml
- filename: zapier-authentications-api-openapi.yml
  format: yaml
  label: Zapier Authentications API
  slug: zapier-authentications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zapier/openapi/zapier-authentications-api-openapi.yml
- filename: zapier-categories-api-openapi.yml
  format: yaml
  label: Zapier Categories API
  slug: zapier-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zapier/openapi/zapier-categories-api-openapi.yml
- filename: zapier-experimental-api-openapi.yml
  format: yaml
  label: Zapier Experimental API
  slug: zapier-experimental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zapier/openapi/zapier-experimental-api-openapi.yml
- filename: zapier-inputs-api-openapi.yml
  format: yaml
  label: Zapier Inputs API
  slug: zapier-inputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zapier/openapi/zapier-inputs-api-openapi.yml
- filename: zapier-outputs-api-openapi.yml
  format: yaml
  label: Zapier Outputs API
  slug: zapier-outputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zapier/openapi/zapier-outputs-api-openapi.yml
- filename: zapier-zap-templates-api-openapi.yml
  format: yaml
  label: Zapier Zap Templates API
  slug: zapier-zap-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zapier/openapi/zapier-zap-templates-api-openapi.yml
- filename: zapier-zaps-api-openapi.yml
  format: yaml
  label: Zapier Zaps API
  slug: zapier-zaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zapier/openapi/zapier-zaps-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "certainly.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zapier.com
  mta_sts: true
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: zapier.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 22 00:19:04 2027 GMT
  host: actions.zapier.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: api.zapier.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zapier Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zapier, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zapier
provider_slug: zapier
slug: zapier-domain-security
source_filename: zapier-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zapier.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: actions.zapier.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 00:19:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.zapier.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: zapier.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"certainly.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n\
  \  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 7\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zapier/security/zapier-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Zapier
- Integration
- iPaaS
- Workflow Automation
- Automation
- No-Code
- App Integration
- AI workflow
- Enterprise Security
- Workflow Orchestration
---
