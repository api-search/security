---
api_specs:
- filename: tenderlead-co-uk-access-request-api-openapi.yml
  format: yaml
  label: TenderLead Access Request API
  slug: tenderlead-co-uk-access-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenderlead-co-uk/openapi/tenderlead-co-uk-access-request-api-openapi.yml
- filename: tenderlead-co-uk-auth-api-openapi.yml
  format: yaml
  label: TenderLead Auth API
  slug: tenderlead-co-uk-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenderlead-co-uk/openapi/tenderlead-co-uk-auth-api-openapi.yml
- filename: tenderlead-co-uk-briefs-api-openapi.yml
  format: yaml
  label: TenderLead Briefs API
  slug: tenderlead-co-uk-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenderlead-co-uk/openapi/tenderlead-co-uk-briefs-api-openapi.yml
- filename: tenderlead-co-uk-feedback-api-openapi.yml
  format: yaml
  label: TenderLead Feedback API
  slug: tenderlead-co-uk-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenderlead-co-uk/openapi/tenderlead-co-uk-feedback-api-openapi.yml
- filename: tenderlead-co-uk-unsubscribe-api-openapi.yml
  format: yaml
  label: TenderLead Unsubscribe API
  slug: tenderlead-co-uk-unsubscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenderlead-co-uk/openapi/tenderlead-co-uk-unsubscribe-api-openapi.yml
- filename: tenderlead-co-uk-waitlist-api-openapi.yml
  format: yaml
  label: TenderLead Waitlist API
  slug: tenderlead-co-uk-waitlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenderlead-co-uk/openapi/tenderlead-co-uk-waitlist-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tenderlead.co.uk
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 07:31:31 2027 GMT
  host: tenderlead.co.uk
  hsts: true
  hsts_max_age: 31536000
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
name: TenderLead Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TenderLead, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: TenderLead
provider_slug: tenderlead-co-uk
slug: tenderlead-co-uk-domain-security
source_filename: tenderlead-co-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tenderlead.co.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 07:31:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tenderlead.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tenderlead-co-uk/security/tenderlead-co-uk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Tender
- Procurement
- United Kingdom
- Software-as-a-Service
---
