---
api_specs:
- filename: federal-railroad-administration-accidents-api-openapi.yml
  format: yaml
  label: Federal Railroad Administration Accidents API
  slug: federal-railroad-administration-accidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/federal-railroad-administration/openapi/federal-railroad-administration-accidents-api-openapi.yml
- filename: federal-railroad-administration-crossings-api-openapi.yml
  format: yaml
  label: Federal Railroad Administration Crossings API
  slug: federal-railroad-administration-crossings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/federal-railroad-administration/openapi/federal-railroad-administration-crossings-api-openapi.yml
- filename: federal-railroad-administration-incidents-api-openapi.yml
  format: yaml
  label: Federal Railroad Administration Incidents API
  slug: federal-railroad-administration-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/federal-railroad-administration/openapi/federal-railroad-administration-incidents-api-openapi.yml
- filename: federal-railroad-administration-inspections-api-openapi.yml
  format: yaml
  label: Federal Railroad Administration Inspections API
  slug: federal-railroad-administration-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/federal-railroad-administration/openapi/federal-railroad-administration-inspections-api-openapi.yml
- filename: federal-railroad-administration-operational-data-api-openapi.yml
  format: yaml
  label: Federal Railroad Administration Operational Data API
  slug: federal-railroad-administration-operational-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/federal-railroad-administration/openapi/federal-railroad-administration-operational-data-api-openapi.yml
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
  domain: dot.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - microsoft
hosts:
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: www.fra.dot.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: safetydata.fra.dot.gov
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Federal Railroad Administration Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Federal Railroad Administration, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Federal Railroad Administration
provider_slug: federal-railroad-administration
slug: federal-railroad-administration-domain-security
source_filename: federal-railroad-administration-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fra.dot.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: null\n- host: safetydata.fra.dot.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: dot.gov\n  dnssec: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/federal-railroad-administration/security/federal-railroad-administration-domain-security.yml
summary_line: TLSv1.2 · DNSSEC · DMARC
tags:
- Federal Government
- Railroads
- Safety
- Transportation
---
