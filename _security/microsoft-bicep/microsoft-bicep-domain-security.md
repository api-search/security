---
api_specs:
- filename: microsoft-bicep-deployments-api-openapi.yml
  format: yaml
  label: Microsoft Bicep Deployments API
  slug: microsoft-bicep-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-bicep/openapi/microsoft-bicep-deployments-api-openapi.yml
- filename: microsoft-bicep-template-spec-versions-api-openapi.yml
  format: yaml
  label: Microsoft Bicep Template Spec Versions API
  slug: microsoft-bicep-template-spec-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-bicep/openapi/microsoft-bicep-template-spec-versions-api-openapi.yml
- filename: microsoft-bicep-template-specs-api-openapi.yml
  format: yaml
  label: Microsoft Bicep Template Specs API
  slug: microsoft-bicep-template-specs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-bicep/openapi/microsoft-bicep-template-specs-api-openapi.yml
description: ''
domains:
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
  domain: azure.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 17 19:55:21 2027 GMT
  host: www.microsoft.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  7 23:37:09 2027 GMT
  host: docs.microsoft.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 09:40:04 2027 GMT
  host: management.azure.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Microsoft Bicep Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Microsoft Bicep, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Microsoft Bicep
provider_slug: microsoft-bicep
slug: microsoft-bicep-domain-security
source_filename: microsoft-bicep-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:55:21 2027 GMT\n  hsts: false\n- host: docs.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:37:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: management.azure.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 09:40:04 2027 GMT\n  hsts: null\ndomains:\n- domain: microsoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: azure.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/microsoft-bicep/security/microsoft-bicep-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- ARM Templates
- Microsoft Azure
- Cloud
- Deployment
- DevOps
- Infrastructure as Code
---
