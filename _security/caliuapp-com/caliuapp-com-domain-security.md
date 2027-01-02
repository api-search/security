---
api_specs:
- filename: caliuapp-com-api-keys-api-openapi.yml
  format: yaml
  label: Caliu API Keys API
  slug: caliuapp-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caliuapp-com/openapi/caliuapp-com-api-keys-api-openapi.yml
- filename: caliuapp-com-attachments-api-openapi.yml
  format: yaml
  label: Caliu Attachments API
  slug: caliuapp-com-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caliuapp-com/openapi/caliuapp-com-attachments-api-openapi.yml
- filename: caliuapp-com-auth-api-openapi.yml
  format: yaml
  label: Caliu Auth API
  slug: caliuapp-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caliuapp-com/openapi/caliuapp-com-auth-api-openapi.yml
- filename: caliuapp-com-devices-api-openapi.yml
  format: yaml
  label: Caliu Devices API
  slug: caliuapp-com-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caliuapp-com/openapi/caliuapp-com-devices-api-openapi.yml
- filename: caliuapp-com-export-api-openapi.yml
  format: yaml
  label: Caliu Export API
  slug: caliuapp-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caliuapp-com/openapi/caliuapp-com-export-api-openapi.yml
- filename: caliuapp-com-notes-api-openapi.yml
  format: yaml
  label: Caliu Notes API
  slug: caliuapp-com-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caliuapp-com/openapi/caliuapp-com-notes-api-openapi.yml
- filename: caliuapp-com-reminders-api-openapi.yml
  format: yaml
  label: Caliu Reminders API
  slug: caliuapp-com-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caliuapp-com/openapi/caliuapp-com-reminders-api-openapi.yml
- filename: caliuapp-com-subscription-api-openapi.yml
  format: yaml
  label: Caliu Subscription API
  slug: caliuapp-com-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caliuapp-com/openapi/caliuapp-com-subscription-api-openapi.yml
- filename: caliuapp-com-tags-api-openapi.yml
  format: yaml
  label: Caliu Tags API
  slug: caliuapp-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caliuapp-com/openapi/caliuapp-com-tags-api-openapi.yml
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
  domain: caliuapp.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 07:55:48 2027 GMT
  host: caliuapp.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 17:19:08 2027 GMT
  host: api.caliuapp.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Caliu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Caliu, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Caliu
provider_slug: caliuapp-com
slug: caliuapp-com-domain-security
source_filename: caliuapp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: caliuapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 07:55:48 2027 GMT\n  hsts: false\n- host: api.caliuapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 17:19:08 2027 GMT\n  hsts: null\ndomains:\n- domain: caliuapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/caliuapp-com/security/caliuapp-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Note Taking
- Privacy
- Local-First
- Markdown
- Cross-Platform
---
