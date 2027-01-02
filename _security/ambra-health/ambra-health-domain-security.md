---
api_specs:
- filename: ambra-health-accounts-api-openapi.yml
  format: yaml
  label: Ambra Health Accounts API
  slug: ambra-health-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambra-health/openapi/ambra-health-accounts-api-openapi.yml
- filename: ambra-health-groups-api-openapi.yml
  format: yaml
  label: Ambra Health Groups API
  slug: ambra-health-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambra-health/openapi/ambra-health-groups-api-openapi.yml
- filename: ambra-health-namespaces-api-openapi.yml
  format: yaml
  label: Ambra Health Namespaces API
  slug: ambra-health-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambra-health/openapi/ambra-health-namespaces-api-openapi.yml
- filename: ambra-health-patients-api-openapi.yml
  format: yaml
  label: Ambra Health Patients API
  slug: ambra-health-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambra-health/openapi/ambra-health-patients-api-openapi.yml
- filename: ambra-health-session-api-openapi.yml
  format: yaml
  label: Ambra Health Session API
  slug: ambra-health-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambra-health/openapi/ambra-health-session-api-openapi.yml
- filename: ambra-health-sharing-api-openapi.yml
  format: yaml
  label: Ambra Health Sharing API
  slug: ambra-health-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambra-health/openapi/ambra-health-sharing-api-openapi.yml
- filename: ambra-health-storage-images-api-openapi.yml
  format: yaml
  label: Ambra Health Storage & Images API
  slug: ambra-health-storage-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambra-health/openapi/ambra-health-storage-images-api-openapi.yml
- filename: ambra-health-studies-api-openapi.yml
  format: yaml
  label: Ambra Health Studies API
  slug: ambra-health-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambra-health/openapi/ambra-health-studies-api-openapi.yml
- filename: ambra-health-users-api-openapi.yml
  format: yaml
  label: Ambra Health Users API
  slug: ambra-health-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambra-health/openapi/ambra-health-users-api-openapi.yml
- filename: ambra-health-webhooks-api-openapi.yml
  format: yaml
  label: Ambra Health Webhooks API
  slug: ambra-health-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambra-health/openapi/ambra-health-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "godaddy.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ambrahealth.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazontrust.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dicomgrid.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 13 15:58:01 2027 GMT
  host: ambrahealth.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 23:59:59 2027 GMT
  host: access.dicomgrid.com
  hsts: true
  hsts_max_age: 31550000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ambra Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ambra Health, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ambra Health
provider_slug: ambra-health
slug: ambra-health-domain-security
source_filename: ambra-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ambrahealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 15:58:01 2027 GMT\n  hsts: false\n- host: access.dicomgrid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31550000\ndomains:\n- domain: ambrahealth.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: dicomgrid.com\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ambra-health/security/ambra-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Medical Imaging
- DICOM
- Healthcare
- PACS
- Image Exchange
- Interoperability
- VNA
- Cloud Imaging
---
