---
api_specs:
- filename: classquill-com-billing-api-openapi.yml
  format: yaml
  label: ClassQuill Billing API
  slug: classquill-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classquill-com/openapi/classquill-com-billing-api-openapi.yml
- filename: classquill-com-blog-api-openapi.yml
  format: yaml
  label: ClassQuill Blog API
  slug: classquill-com-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classquill-com/openapi/classquill-com-blog-api-openapi.yml
- filename: classquill-com-bookings-api-openapi.yml
  format: yaml
  label: ClassQuill Bookings API
  slug: classquill-com-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classquill-com/openapi/classquill-com-bookings-api-openapi.yml
- filename: classquill-com-coursework-api-openapi.yml
  format: yaml
  label: ClassQuill Coursework API
  slug: classquill-com-coursework-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classquill-com/openapi/classquill-com-coursework-api-openapi.yml
- filename: classquill-com-curriculum-api-openapi.yml
  format: yaml
  label: ClassQuill Curriculum API
  slug: classquill-com-curriculum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classquill-com/openapi/classquill-com-curriculum-api-openapi.yml
- filename: classquill-com-general-api-openapi.yml
  format: yaml
  label: ClassQuill General API
  slug: classquill-com-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classquill-com/openapi/classquill-com-general-api-openapi.yml
- filename: classquill-com-operations-api-openapi.yml
  format: yaml
  label: ClassQuill Operations API
  slug: classquill-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classquill-com/openapi/classquill-com-operations-api-openapi.yml
- filename: classquill-com-pricing-api-openapi.yml
  format: yaml
  label: ClassQuill Pricing API
  slug: classquill-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classquill-com/openapi/classquill-com-pricing-api-openapi.yml
- filename: classquill-com-reports-api-openapi.yml
  format: yaml
  label: ClassQuill Reports API
  slug: classquill-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classquill-com/openapi/classquill-com-reports-api-openapi.yml
- filename: classquill-com-sessions-api-openapi.yml
  format: yaml
  label: ClassQuill Sessions API
  slug: classquill-com-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classquill-com/openapi/classquill-com-sessions-api-openapi.yml
- filename: classquill-com-students-parents-api-openapi.yml
  format: yaml
  label: ClassQuill Students & Parents API
  slug: classquill-com-students-parents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classquill-com/openapi/classquill-com-students-parents-api-openapi.yml
- filename: classquill-com-tutors-api-openapi.yml
  format: yaml
  label: ClassQuill Tutors API
  slug: classquill-com-tutors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classquill-com/openapi/classquill-com-tutors-api-openapi.yml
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
  domain: classquill.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 06:46:17 2027 GMT
  host: classquill.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Jan 18 00:26:19 2027 GMT
  host: docs.classquill.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ClassQuill Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ClassQuill, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ClassQuill
provider_slug: classquill-com
slug: classquill-com-domain-security
source_filename: classquill-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: classquill.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 06:46:17 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.classquill.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 00:26:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: classquill.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/classquill-com/security/classquill-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Tutoring
- Scheduling
- Invoicing
- Payroll
- Learning Platform
- Education
---
