---
api_specs:
- filename: provet-cloud-appointments-api-openapi.yml
  format: yaml
  label: Provet Cloud Appointments API
  slug: provet-cloud-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/provet-cloud/openapi/provet-cloud-appointments-api-openapi.yml
- filename: provet-cloud-billing-api-openapi.yml
  format: yaml
  label: Provet Cloud Billing API
  slug: provet-cloud-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/provet-cloud/openapi/provet-cloud-billing-api-openapi.yml
- filename: provet-cloud-clients-api-openapi.yml
  format: yaml
  label: Provet Cloud Clients API
  slug: provet-cloud-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/provet-cloud/openapi/provet-cloud-clients-api-openapi.yml
- filename: provet-cloud-consultations-api-openapi.yml
  format: yaml
  label: Provet Cloud Consultations API
  slug: provet-cloud-consultations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/provet-cloud/openapi/provet-cloud-consultations-api-openapi.yml
- filename: provet-cloud-patients-api-openapi.yml
  format: yaml
  label: Provet Cloud Patients API
  slug: provet-cloud-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/provet-cloud/openapi/provet-cloud-patients-api-openapi.yml
- filename: provet-cloud-reference-data-api-openapi.yml
  format: yaml
  label: Provet Cloud Reference Data API
  slug: provet-cloud-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/provet-cloud/openapi/provet-cloud-reference-data-api-openapi.yml
- filename: provet-cloud-webhooks-api-openapi.yml
  format: yaml
  label: Provet Cloud Webhooks API
  slug: provet-cloud-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/provet-cloud/openapi/provet-cloud-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: provet.cloud
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: provetcloud.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Feb  6 18:41:33 2027 GMT
  host: www.provet.cloud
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
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: developers.provetcloud.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Provet Cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Provet Cloud, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Provet Cloud
provider_slug: provet-cloud
slug: provet-cloud-domain-security
source_filename: provet-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.provet.cloud\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 18:41:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.provetcloud.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: provet.cloud\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: provetcloud.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/provet-cloud/security/provet-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Veterinary
- Practice Management
- PIMS
- Healthcare
- Nordhealth
- Animal Health
- Appointments
- Billing
---
