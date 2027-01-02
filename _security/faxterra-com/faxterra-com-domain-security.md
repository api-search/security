---
api_specs:
- filename: faxterra-com-account-api-openapi.yml
  format: yaml
  label: FaxTerra Account API
  slug: faxterra-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faxterra-com/openapi/faxterra-com-account-api-openapi.yml
- filename: faxterra-com-billing-api-openapi.yml
  format: yaml
  label: FaxTerra Billing API
  slug: faxterra-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faxterra-com/openapi/faxterra-com-billing-api-openapi.yml
- filename: faxterra-com-faxes-api-openapi.yml
  format: yaml
  label: FaxTerra Faxes API
  slug: faxterra-com-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faxterra-com/openapi/faxterra-com-faxes-api-openapi.yml
- filename: faxterra-com-meta-api-openapi.yml
  format: yaml
  label: FaxTerra Meta API
  slug: faxterra-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faxterra-com/openapi/faxterra-com-meta-api-openapi.yml
- filename: faxterra-com-numbers-api-openapi.yml
  format: yaml
  label: FaxTerra Numbers API
  slug: faxterra-com-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faxterra-com/openapi/faxterra-com-numbers-api-openapi.yml
- filename: faxterra-com-received-faxes-api-openapi.yml
  format: yaml
  label: FaxTerra Received faxes API
  slug: faxterra-com-received-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faxterra-com/openapi/faxterra-com-received-faxes-api-openapi.yml
- filename: faxterra-com-sign-in-api-openapi.yml
  format: yaml
  label: FaxTerra Sign In API
  slug: faxterra-com-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faxterra-com/openapi/faxterra-com-sign-in-api-openapi.yml
- filename: faxterra-com-uploads-api-openapi.yml
  format: yaml
  label: FaxTerra Uploads API
  slug: faxterra-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faxterra-com/openapi/faxterra-com-uploads-api-openapi.yml
- filename: faxterra-com-webhooks-api-openapi.yml
  format: yaml
  label: FaxTerra Webhooks API
  slug: faxterra-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faxterra-com/openapi/faxterra-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: faxterra.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 04:05:03 2027 GMT
  host: faxterra.com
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
name: FaxTerra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FaxTerra, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FaxTerra
provider_slug: faxterra-com
slug: faxterra-com-domain-security
source_filename: faxterra-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: faxterra.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 04:05:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: faxterra.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/faxterra-com/security/faxterra-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fax
- Online Fax
- Communications
---
