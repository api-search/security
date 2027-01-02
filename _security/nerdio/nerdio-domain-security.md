---
api_specs:
- filename: nerdio-health-api-openapi.yml
  format: yaml
  label: Nerdio Health API
  slug: nerdio-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdio/openapi/nerdio-health-api-openapi.yml
- filename: nerdio-install-api-openapi.yml
  format: yaml
  label: Nerdio Install API
  slug: nerdio-install-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdio/openapi/nerdio-install-api-openapi.yml
- filename: nerdio-invoices-api-openapi.yml
  format: yaml
  label: Nerdio Invoices API
  slug: nerdio-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdio/openapi/nerdio-invoices-api-openapi.yml
- filename: nerdio-usage-api-openapi.yml
  format: yaml
  label: Nerdio Usage API
  slug: nerdio-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdio/openapi/nerdio-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getnerdio.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - miro
  - stripe
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: azurewebsites.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  9 01:01:07 2027 GMT
  host: getnerdio.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 23:40:28 2027 GMT
  host: nmehelp.getnerdio.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: your-nme-app.azurewebsites.net
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nerdio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nerdio, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nerdio
provider_slug: nerdio
slug: nerdio-domain-security
source_filename: nerdio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getnerdio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 01:01:07 2027 GMT\n  hsts: null\n- host: nmehelp.getnerdio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:40:28 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\n- host: your-nme-app.azurewebsites.net\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: getnerdio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - miro\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: azurewebsites.net\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nerdio/security/nerdio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Azure Virtual Desktop
- Windows 365
- Virtual Desktop Infrastructure
- Cloud Desktop Management
- Microsoft Intune
- Managed Service Providers
- Cloud Cost Optimization
- Endpoint Management
- IT Automation
---
