---
api_specs:
- filename: horizoniq-action-items-api-openapi.yml
  format: yaml
  label: HorizonIQ Action Items API
  slug: horizoniq-action-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horizoniq/openapi/horizoniq-action-items-api-openapi.yml
- filename: horizoniq-billing-api-openapi.yml
  format: yaml
  label: HorizonIQ Billing API
  slug: horizoniq-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horizoniq/openapi/horizoniq-billing-api-openapi.yml
- filename: horizoniq-devices-api-openapi.yml
  format: yaml
  label: HorizonIQ Devices API
  slug: horizoniq-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horizoniq/openapi/horizoniq-devices-api-openapi.yml
- filename: horizoniq-images-api-openapi.yml
  format: yaml
  label: HorizonIQ Images API
  slug: horizoniq-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horizoniq/openapi/horizoniq-images-api-openapi.yml
- filename: horizoniq-managed-firewalls-api-openapi.yml
  format: yaml
  label: HorizonIQ Managed Firewalls API
  slug: horizoniq-managed-firewalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horizoniq/openapi/horizoniq-managed-firewalls-api-openapi.yml
- filename: horizoniq-servers-api-openapi.yml
  format: yaml
  label: HorizonIQ Servers API
  slug: horizoniq-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horizoniq/openapi/horizoniq-servers-api-openapi.yml
- filename: horizoniq-ssl-certificates-api-openapi.yml
  format: yaml
  label: HorizonIQ SSL Certificates API
  slug: horizoniq-ssl-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horizoniq/openapi/horizoniq-ssl-certificates-api-openapi.yml
- filename: horizoniq-support-api-openapi.yml
  format: yaml
  label: HorizonIQ Support API
  slug: horizoniq-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horizoniq/openapi/horizoniq-support-api-openapi.yml
- filename: horizoniq-user-accounts-api-openapi.yml
  format: yaml
  label: HorizonIQ User Accounts API
  slug: horizoniq-user-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horizoniq/openapi/horizoniq-user-accounts-api-openapi.yml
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
  domain: horizoniq.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 19 12:21:55 2027 GMT
  host: www.horizoniq.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: compass-horizoniq.readme.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 16 21:21:29 2027 GMT
  host: api.compass.horizoniq.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HorizonIQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HorizonIQ, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: HorizonIQ
provider_slug: horizoniq
slug: horizoniq-domain-security
source_filename: horizoniq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.horizoniq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 12:21:55 2027 GMT\n  hsts: false\n- host: compass-horizoniq.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.compass.horizoniq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 21:21:29 2027 GMT\n  hsts: null\ndomains:\n- domain: horizoniq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/horizoniq/security/horizoniq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Enterprise
- Cloud
- Bare Metal
- Infrastructure
- Private Cloud
- Hosting
- Data Center
- Compute
- Storage
---
