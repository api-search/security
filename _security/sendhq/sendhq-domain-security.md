---
api_specs:
- filename: sendhq-account-and-billing-api-openapi.yml
  format: yaml
  label: SendHQ Account and billing API
  slug: sendhq-account-and-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendhq/openapi/sendhq-account-and-billing-api-openapi.yml
- filename: sendhq-deliverability-api-openapi.yml
  format: yaml
  label: SendHQ Deliverability API
  slug: sendhq-deliverability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendhq/openapi/sendhq-deliverability-api-openapi.yml
- filename: sendhq-domains-api-openapi.yml
  format: yaml
  label: SendHQ Domains API
  slug: sendhq-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendhq/openapi/sendhq-domains-api-openapi.yml
- filename: sendhq-drafts-and-attachments-api-openapi.yml
  format: yaml
  label: SendHQ Drafts and attachments API
  slug: sendhq-drafts-and-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendhq/openapi/sendhq-drafts-and-attachments-api-openapi.yml
- filename: sendhq-emails-and-threads-api-openapi.yml
  format: yaml
  label: SendHQ Emails and threads API
  slug: sendhq-emails-and-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendhq/openapi/sendhq-emails-and-threads-api-openapi.yml
- filename: sendhq-hosted-templates-api-openapi.yml
  format: yaml
  label: SendHQ Hosted templates API
  slug: sendhq-hosted-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendhq/openapi/sendhq-hosted-templates-api-openapi.yml
- filename: sendhq-inbound-email-api-openapi.yml
  format: yaml
  label: SendHQ Inbound email API
  slug: sendhq-inbound-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendhq/openapi/sendhq-inbound-email-api-openapi.yml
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
  domain: sendhq.cc
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
hosts:
- cert_expires: Feb 12 18:30:58 2027 GMT
  host: sendhq.cc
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SendHQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SendHQ, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SendHQ
provider_slug: sendhq
slug: sendhq-domain-security
source_filename: sendhq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sendhq.cc\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 18:30:58 2027 GMT\n  hsts: false\ndomains:\n- domain: sendhq.cc\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sendhq/security/sendhq-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Email API
- Transactional Email
- Inbound Email
- Deliverability
---
