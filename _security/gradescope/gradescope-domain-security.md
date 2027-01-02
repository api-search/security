---
api_specs:
- filename: gradescope-openapi.yml
  format: yaml
  label: Gradescope LTI Integration
  slug: gradescope-lti-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradescope/openapi/_original/gradescope-openapi.yml
- filename: gradescope-openapi.yml
  format: yaml
  label: Gradescope Courses API
  slug: gradescope-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradescope/openapi/_original/gradescope-openapi.yml
- filename: gradescope-openapi.yml
  format: yaml
  label: Gradescope Assignments API
  slug: gradescope-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradescope/openapi/_original/gradescope-openapi.yml
- filename: gradescope-openapi.yml
  format: yaml
  label: Gradescope Submissions API
  slug: gradescope-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradescope/openapi/_original/gradescope-openapi.yml
- filename: gradescope-openapi.yml
  format: yaml
  label: Gradescope Grades API
  slug: gradescope-grades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradescope/openapi/_original/gradescope-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:devops+caa@turnitin.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gradescope.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue " amazontrust.com"
  - 0 issue "comodoca.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readthedocs.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jul  1 00:08:32 2027 GMT
  host: www.gradescope.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 15 23:44:37 2027 GMT
  host: guides.gradescope.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 14:17:17 2027 GMT
  host: gradescope-autograders.readthedocs.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gradescope Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gradescope, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gradescope
provider_slug: gradescope
slug: gradescope-domain-security
source_filename: gradescope-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gradescope.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jul  1 00:08:32 2027 GMT\n  hsts: false\n- host: guides.gradescope.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:44:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: gradescope-autograders.readthedocs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:17:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: gradescope.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:devops+caa@turnitin.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readthedocs.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \" amazontrust.com\"\n  - 0 issue \"comodoca.com\"\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gradescope/security/gradescope-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Education
- EdTech
- Grading
- Assessment
- LTI
---
