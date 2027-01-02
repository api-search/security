---
api_specs:
- filename: dane-biznes-gov-pl-public-fbc-service-descriptions-controller-api-openapi.yml
  format: yaml
  label: Hurtownia danych CEIDG i Biznes.gov.pl Public Fbc Service Descriptions Controller API
  slug: dane-biznes-gov-pl-public-fbc-service-descriptions-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dane-biznes-gov-pl/openapi/dane-biznes-gov-pl-public-fbc-service-descriptions-controller-api-openapi.yml
- filename: dane-biznes-gov-pl-resource-api-openapi.yml
  format: yaml
  label: Hurtownia danych CEIDG i Biznes.gov.pl Resource API
  slug: dane-biznes-gov-pl-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dane-biznes-gov-pl/openapi/dane-biznes-gov-pl-resource-api-openapi.yml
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
  domain: biznes.gov.pl
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 23:59:59 2027 GMT
  host: dane.biznes.gov.pl
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: akademia.biznes.gov.pl
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: konfigurator.biznes.gov.pl
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hurtownia danych CEIDG i Biznes.gov.pl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hurtownia danych CEIDG i Biznes.gov.pl, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Hurtownia danych CEIDG i Biznes.gov.pl
provider_slug: dane-biznes-gov-pl
slug: dane-biznes-gov-pl-domain-security
source_filename: dane-biznes-gov-pl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dane.biznes.gov.pl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: akademia.biznes.gov.pl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: konfigurator.biznes.gov.pl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: biznes.gov.pl\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/dane-biznes-gov-pl/security/dane-biznes-gov-pl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Government
- Business Registry
- Open Data
- Poland
- Companies
- Public Sector
---
