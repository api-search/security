---
api_specs:
- filename: getcourier-dev-accounts-api-openapi.yml
  format: yaml
  label: Nuvidian AI, LLC Accounts API
  slug: getcourier-dev-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcourier-dev/openapi/getcourier-dev-accounts-api-openapi.yml
- filename: getcourier-dev-deposits-api-openapi.yml
  format: yaml
  label: Nuvidian AI, LLC Deposits API
  slug: getcourier-dev-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcourier-dev/openapi/getcourier-dev-deposits-api-openapi.yml
- filename: getcourier-dev-inboxes-api-openapi.yml
  format: yaml
  label: Nuvidian AI, LLC Inboxes API
  slug: getcourier-dev-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcourier-dev/openapi/getcourier-dev-inboxes-api-openapi.yml
- filename: getcourier-dev-meta-api-openapi.yml
  format: yaml
  label: Nuvidian AI, LLC Meta API
  slug: getcourier-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcourier-dev/openapi/getcourier-dev-meta-api-openapi.yml
- filename: getcourier-dev-sandbox-api-openapi.yml
  format: yaml
  label: Nuvidian AI, LLC Sandbox API
  slug: getcourier-dev-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcourier-dev/openapi/getcourier-dev-sandbox-api-openapi.yml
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
  domain: getcourier.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 12:35:57 2027 GMT
  host: getcourier.dev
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
name: Nuvidian AI, LLC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nuvidian AI, LLC, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nuvidian AI, LLC
provider_slug: getcourier-dev
slug: getcourier-dev-domain-security
source_filename: getcourier-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getcourier.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 12:35:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: getcourier.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getcourier-dev/security/getcourier-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email
- Artificial Intelligence
- Agents
- Automation
- Services
---
