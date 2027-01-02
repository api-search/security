---
api_specs:
- filename: dvla-gov-uk-authenticate-user-api-openapi.yml
  format: yaml
  label: Driver and Vehicle Licensing Agency (DVLA) Authenticate User API
  slug: dvla-gov-uk-authenticate-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dvla-gov-uk/openapi/dvla-gov-uk-authenticate-user-api-openapi.yml
- filename: dvla-gov-uk-change-api-key-api-openapi.yml
  format: yaml
  label: Driver and Vehicle Licensing Agency (DVLA) Change API Key API
  slug: dvla-gov-uk-change-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dvla-gov-uk/openapi/dvla-gov-uk-change-api-key-api-openapi.yml
- filename: dvla-gov-uk-change-password-api-openapi.yml
  format: yaml
  label: Driver and Vehicle Licensing Agency (DVLA) Change Password API
  slug: dvla-gov-uk-change-password-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dvla-gov-uk/openapi/dvla-gov-uk-change-password-api-openapi.yml
- filename: dvla-gov-uk-full-driver-enquiry-api-api-openapi.yml
  format: yaml
  label: Driver and Vehicle Licensing Agency (DVLA) Full Driver Enquiry API
  slug: dvla-gov-uk-full-driver-enquiry-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dvla-gov-uk/openapi/dvla-gov-uk-full-driver-enquiry-api-api-openapi.yml
- filename: dvla-gov-uk-new-password-api-openapi.yml
  format: yaml
  label: Driver and Vehicle Licensing Agency (DVLA) New Password API
  slug: dvla-gov-uk-new-password-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dvla-gov-uk/openapi/dvla-gov-uk-new-password-api-openapi.yml
- filename: dvla-gov-uk-print-api-openapi.yml
  format: yaml
  label: Driver and Vehicle Licensing Agency (DVLA) Print API
  slug: dvla-gov-uk-print-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dvla-gov-uk/openapi/dvla-gov-uk-print-api-openapi.yml
- filename: dvla-gov-uk-renewal-api-openapi.yml
  format: yaml
  label: Driver and Vehicle Licensing Agency (DVLA) Renewal API
  slug: dvla-gov-uk-renewal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dvla-gov-uk/openapi/dvla-gov-uk-renewal-api-openapi.yml
- filename: dvla-gov-uk-vehicle-api-openapi.yml
  format: yaml
  label: Driver and Vehicle Licensing Agency (DVLA) Vehicle API
  slug: dvla-gov-uk-vehicle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dvla-gov-uk/openapi/dvla-gov-uk-vehicle-api-openapi.yml
- filename: dvla-gov-uk-vehicle-keeper-api-openapi.yml
  format: yaml
  label: Driver and Vehicle Licensing Agency (DVLA) Vehicle Keeper API
  slug: dvla-gov-uk-vehicle-keeper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dvla-gov-uk/openapi/dvla-gov-uk-vehicle-keeper-api-openapi.yml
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
  domain: api.gov.uk
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May  5 23:59:59 2027 GMT
  host: developer-portal.driver-vehicle-licensing.api.gov.uk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 23:59:59 2027 GMT
  host: driver-vehicle-licensing.api.gov.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 23:59:59 2027 GMT
  host: uat.driver-vehicle-licensing.api.gov.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Driver and Vehicle Licensing Agency (DVLA) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Driver and Vehicle Licensing Agency (DVLA), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Driver and Vehicle Licensing Agency (DVLA)
provider_slug: dvla-gov-uk
slug: dvla-gov-uk-domain-security
source_filename: dvla-gov-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer-portal.driver-vehicle-licensing.api.gov.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: false\n- host: driver-vehicle-licensing.api.gov.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:59:59 2027 GMT\n  hsts: null\n- host: uat.driver-vehicle-licensing.api.gov.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: api.gov.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dvla-gov-uk/security/dvla-gov-uk-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Government
- United Kingdom
- Vehicles
- Driving Licences
- Transportation
- Public Sector
---
