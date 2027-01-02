---
api_specs:
- filename: power-platform-applications-api-openapi.yml
  format: yaml
  label: Microsoft Power Platform APIs Applications API
  slug: power-platform-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/power-platform/openapi/power-platform-applications-api-openapi.yml
- filename: power-platform-environments-api-openapi.yml
  format: yaml
  label: Microsoft Power Platform APIs Environments API
  slug: power-platform-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/power-platform/openapi/power-platform-environments-api-openapi.yml
- filename: power-platform-flow-runs-api-openapi.yml
  format: yaml
  label: Microsoft Power Platform APIs Flow Runs API
  slug: power-platform-flow-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/power-platform/openapi/power-platform-flow-runs-api-openapi.yml
- filename: power-platform-licensing-api-openapi.yml
  format: yaml
  label: Microsoft Power Platform APIs Licensing API
  slug: power-platform-licensing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/power-platform/openapi/power-platform-licensing-api-openapi.yml
- filename: power-platform-metadata-api-openapi.yml
  format: yaml
  label: Microsoft Power Platform Metadata API
  slug: microsoft-power-platform-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/power-platform/openapi/power-platform-metadata-api-openapi.yml
- filename: power-platform-records-api-openapi.yml
  format: yaml
  label: Microsoft Power Platform Records API
  slug: microsoft-power-platform-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/power-platform/openapi/power-platform-records-api-openapi.yml
- filename: power-platform-accounts-api-openapi.yml
  format: yaml
  label: Microsoft Power Platform APIs Accounts API
  slug: power-platform-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/power-platform/openapi/power-platform-accounts-api-openapi.yml
- filename: power-platform-enterprisepolicies-api-openapi.yml
  format: yaml
  label: Microsoft Power Platform APIs Enterprise Policies API
  slug: power-platform-enterprisepolicies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/power-platform/openapi/power-platform-enterprisepolicies-api-openapi.yml
- filename: power-platform-operations-api-openapi.yml
  format: yaml
  label: Microsoft Power Platform APIs Operations API
  slug: power-platform-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/power-platform/openapi/power-platform-operations-api-openapi.yml
- filename: power-platform-privatelinkresources-api-openapi.yml
  format: yaml
  label: Microsoft Power Platform APIs Private Link Resources API
  slug: power-platform-privatelinkresources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/power-platform/openapi/power-platform-privatelinkresources-api-openapi.yml
- filename: power-platform-private-endpoint-connections-api-openapi.yml
  format: yaml
  label: Microsoft Power Platform APIs Private Endpoint Connections API
  slug: power-platform-private-endpoint-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/power-platform/openapi/power-platform-private-endpoint-connections-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: powerapps.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: microsoft.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - facebook
  - google
  - hubspot
  - microsoft
  - openai
  - zoom
hosts:
- cert_expires: Mar  8 12:02:46 2027 GMT
  host: make.powerapps.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 19:55:21 2027 GMT
  host: www.microsoft.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  8 00:23:13 2027 GMT
  host: learn.microsoft.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Microsoft Power Platform APIs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Microsoft Power Platform APIs, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Microsoft Power Platform APIs
provider_slug: power-platform
slug: power-platform-domain-security
source_filename: power-platform-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: make.powerapps.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 12:02:46 2027 GMT\n  hsts: null\n- host: www.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:55:21 2027 GMT\n  hsts: false\n- host: learn.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 00:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: powerapps.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: microsoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/power-platform/security/power-platform-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Business Applications
- Copilot Studio
- Dataverse
- Low-Code
- Microsoft
- No-Code
- Power Pages
- Power Platform
---
