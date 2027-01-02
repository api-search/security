---
api_specs:
- filename: yezza-appointments-api-openapi.yml
  format: yaml
  label: Yezza Appointments API
  slug: yezza-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-appointments-api-openapi.yml
- filename: yezza-custom-fields-api-openapi.yml
  format: yaml
  label: Yezza Custom fields API
  slug: yezza-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-custom-fields-api-openapi.yml
- filename: yezza-medications-api-openapi.yml
  format: yaml
  label: Yezza Medications API
  slug: yezza-medications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-medications-api-openapi.yml
- filename: yezza-patients-api-openapi.yml
  format: yaml
  label: Yezza Patients API
  slug: yezza-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-patients-api-openapi.yml
- filename: yezza-registrations-api-openapi.yml
  format: yaml
  label: Yezza Registrations API
  slug: yezza-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-registrations-api-openapi.yml
- filename: yezza-relationships-api-openapi.yml
  format: yaml
  label: Yezza Relationships API
  slug: yezza-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-relationships-api-openapi.yml
- filename: yezza-services-api-openapi.yml
  format: yaml
  label: Yezza Services API
  slug: yezza-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-services-api-openapi.yml
- filename: yezza-vital-signs-api-openapi.yml
  format: yaml
  label: Yezza Vital signs API
  slug: yezza-vital-signs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-vital-signs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: yezza.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar 11 08:47:35 2027 GMT
  host: yezza.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Yezza Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yezza, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Yezza
provider_slug: yezza
slug: yezza-domain-security
source_filename: yezza-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yezza.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 08:47:35 2027 GMT\n  hsts: false\ndomains:\n- domain: yezza.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yezza/security/yezza-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Healthcare
- Clinic Management
- Electronic Health Records
- Practice Management
- Software-as-a-Service
- Malaysia
- E-Invoicing
---
