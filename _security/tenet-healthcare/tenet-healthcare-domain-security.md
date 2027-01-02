---
api_specs:
- filename: tenet-healthcare-appointments-api-openapi.yml
  format: yaml
  label: Tenet Healthcare Appointments API
  slug: tenet-healthcare-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenet-healthcare/openapi/tenet-healthcare-appointments-api-openapi.yml
- filename: tenet-healthcare-conditions-api-openapi.yml
  format: yaml
  label: Tenet Healthcare Conditions API
  slug: tenet-healthcare-conditions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenet-healthcare/openapi/tenet-healthcare-conditions-api-openapi.yml
- filename: tenet-healthcare-documents-api-openapi.yml
  format: yaml
  label: Tenet Healthcare Documents API
  slug: tenet-healthcare-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenet-healthcare/openapi/tenet-healthcare-documents-api-openapi.yml
- filename: tenet-healthcare-medications-api-openapi.yml
  format: yaml
  label: Tenet Healthcare Medications API
  slug: tenet-healthcare-medications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenet-healthcare/openapi/tenet-healthcare-medications-api-openapi.yml
- filename: tenet-healthcare-observations-api-openapi.yml
  format: yaml
  label: Tenet Healthcare Observations API
  slug: tenet-healthcare-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenet-healthcare/openapi/tenet-healthcare-observations-api-openapi.yml
- filename: tenet-healthcare-patients-api-openapi.yml
  format: yaml
  label: Tenet Healthcare Patients API
  slug: tenet-healthcare-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenet-healthcare/openapi/tenet-healthcare-patients-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: tenethealth.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - cisco
  - docusign
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: tenetcorporate.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  2 20:32:14 2027 GMT
  host: www.tenethealth.com
  hsts: true
  hsts_max_age: 10368000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: www.tenetcorporate.com
  https: false
  https_record:
    present: false
- cert_expires: Mar  2 01:15:38 2027 GMT
  host: www.coniferhealth.com
  hsts: null
  https: true
  https_record:
    alpn:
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
name: Tenet Healthcare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tenet Healthcare, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Tenet Healthcare
provider_slug: tenet-healthcare
slug: tenet-healthcare-domain-security
source_filename: tenet-healthcare-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tenethealth.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 20:32:14 2027 GMT\n  hsts: true\n  hsts_max_age: 10368000\n- host: www.tenetcorporate.com\n  https_record:\n    present: false\n  https: false\n- host: www.coniferhealth.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 01:15:38 2027 GMT\n  hsts: null\ndomains:\n- domain: tenethealth.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - cisco\n  - docusign\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: tenetcorporate.com\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tenet-healthcare/security/tenet-healthcare-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Healthcare
- Hospitals
- Ambulatory Surgery Centers
- Revenue Cycle Management
- Fortune 500
---
