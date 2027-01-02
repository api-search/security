---
api_specs:
- filename: class-fka-classedu-classes-api-openapi.yml
  format: yaml
  label: Class (fka ClassEDU) Classes API
  slug: class-fka-classedu-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/class-fka-classedu/openapi/class-fka-classedu-classes-api-openapi.yml
- filename: class-fka-classedu-enrollments-api-openapi.yml
  format: yaml
  label: Class (fka ClassEDU) Enrollments API
  slug: class-fka-classedu-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/class-fka-classedu/openapi/class-fka-classedu-enrollments-api-openapi.yml
- filename: class-fka-classedu-launch-api-openapi.yml
  format: yaml
  label: Class (fka ClassEDU) Launch API
  slug: class-fka-classedu-launch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/class-fka-classedu/openapi/class-fka-classedu-launch-api-openapi.yml
- filename: class-fka-classedu-reporting-api-openapi.yml
  format: yaml
  label: Class (fka ClassEDU) Reporting API
  slug: class-fka-classedu-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/class-fka-classedu/openapi/class-fka-classedu-reporting-api-openapi.yml
- filename: class-fka-classedu-schedules-api-openapi.yml
  format: yaml
  label: Class (fka ClassEDU) Schedules API
  slug: class-fka-classedu-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/class-fka-classedu/openapi/class-fka-classedu-schedules-api-openapi.yml
- filename: class-fka-classedu-templates-api-openapi.yml
  format: yaml
  label: Class (fka ClassEDU) Templates API
  slug: class-fka-classedu-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/class-fka-classedu/openapi/class-fka-classedu-templates-api-openapi.yml
- filename: class-fka-classedu-users-api-openapi.yml
  format: yaml
  label: Class (fka ClassEDU) Users API
  slug: class-fka-classedu-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/class-fka-classedu/openapi/class-fka-classedu-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: class.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 16 15:45:50 2027 GMT
  host: www.class.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 23:59:59 2027 GMT
  host: developer.class.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: your-organization.class.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Class (fka ClassEDU) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Class (fka ClassEDU), probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Class (fka ClassEDU)
provider_slug: class-fka-classedu
slug: class-fka-classedu-domain-security
source_filename: class-fka-classedu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.class.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 15:45:50 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: developer.class.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:59:59 2027 GMT\n  hsts: false\n- host: your-organization.class.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: class.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/class-fka-classedu/security/class-fka-classedu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Education
- EdTech
- Virtual Classroom
- LMS
- E-Learning
- Training
- Zoom
- Microsoft Teams
- Attendance
---
