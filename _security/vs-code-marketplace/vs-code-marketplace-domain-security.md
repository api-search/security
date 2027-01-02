---
api_specs:
- filename: vs-code-marketplace-assets-api-openapi.yml
  format: yaml
  label: VS Code Marketplace Assets API
  slug: vs-code-marketplace-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vs-code-marketplace/openapi/vs-code-marketplace-assets-api-openapi.yml
- filename: vs-code-marketplace-extensions-api-openapi.yml
  format: yaml
  label: VS Code Marketplace Extensions API
  slug: vs-code-marketplace-extensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vs-code-marketplace/openapi/vs-code-marketplace-extensions-api-openapi.yml
- filename: vs-code-marketplace-publishers-api-openapi.yml
  format: yaml
  label: VS Code Marketplace Publishers API
  slug: vs-code-marketplace-publishers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vs-code-marketplace/openapi/vs-code-marketplace-publishers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: visualstudio.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  8 09:42:05 2027 GMT
  host: marketplace.visualstudio.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VS Code Marketplace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VS Code Marketplace, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: VS Code Marketplace
provider_slug: vs-code-marketplace
slug: vs-code-marketplace-domain-security
source_filename: vs-code-marketplace-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: marketplace.visualstudio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 09:42:05 2027 GMT\n  hsts: null\ndomains:\n- domain: visualstudio.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vs-code-marketplace/security/vs-code-marketplace-domain-security.yml
summary_line: TLSv1.3
tags:
- Developer Tools
- Extensions
- IDE
- Microsoft
---
