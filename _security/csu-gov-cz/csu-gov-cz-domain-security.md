---
api_specs:
- filename: csu-gov-cz-administrace-api-openapi.yml
  format: yaml
  label: Czech Statistical Office (CZSO) Administrace API
  slug: csu-gov-cz-administrace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csu-gov-cz/openapi/csu-gov-cz-administrace-api-openapi.yml
- filename: csu-gov-cz-data-api-openapi.yml
  format: yaml
  label: Czech Statistical Office (CZSO) Data API
  slug: csu-gov-cz-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csu-gov-cz/openapi/csu-gov-cz-data-api-openapi.yml
- filename: csu-gov-cz-dimenze-api-openapi.yml
  format: yaml
  label: Czech Statistical Office (CZSO) Dimenze API
  slug: csu-gov-cz-dimenze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csu-gov-cz/openapi/csu-gov-cz-dimenze-api-openapi.yml
- filename: csu-gov-cz-katalog-api-openapi.yml
  format: yaml
  label: Czech Statistical Office (CZSO) Katalog API
  slug: csu-gov-cz-katalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csu-gov-cz/openapi/csu-gov-cz-katalog-api-openapi.yml
- filename: csu-gov-cz-metadata-api-openapi.yml
  format: yaml
  label: Czech Statistical Office (CZSO) Metadata API
  slug: csu-gov-cz-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csu-gov-cz/openapi/csu-gov-cz-metadata-api-openapi.yml
- filename: csu-gov-cz-sady-api-openapi.yml
  format: yaml
  label: Czech Statistical Office (CZSO) Sady API
  slug: csu-gov-cz-sady-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csu-gov-cz/openapi/csu-gov-cz-sady-api-openapi.yml
- filename: csu-gov-cz-ukazatele-api-openapi.yml
  format: yaml
  label: Czech Statistical Office (CZSO) Ukazatele API
  slug: csu-gov-cz-ukazatele-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csu-gov-cz/openapi/csu-gov-cz-ukazatele-api-openapi.yml
- filename: csu-gov-cz-velikosti-api-openapi.yml
  format: yaml
  label: Czech Statistical Office (CZSO) Velikosti API
  slug: csu-gov-cz-velikosti-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csu-gov-cz/openapi/csu-gov-cz-velikosti-api-openapi.yml
- filename: csu-gov-cz-vybery-api-openapi.yml
  format: yaml
  label: Czech Statistical Office (CZSO) Vybery API
  slug: csu-gov-cz-vybery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csu-gov-cz/openapi/csu-gov-cz-vybery-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: csu.gov.cz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 23 10:02:57 2027 GMT
  host: csu.gov.cz
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 00:44:41 2027 GMT
  host: geodata.csu.gov.cz
  hsts: true
  hsts_max_age: 157680000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 11:30:30 2027 GMT
  host: data.csu.gov.cz
  hsts: true
  hsts_max_age: 157680000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Czech Statistical Office (CZSO) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Czech Statistical Office (CZSO), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Czech Statistical Office (CZSO)
provider_slug: csu-gov-cz
slug: csu-gov-cz-domain-security
source_filename: csu-gov-cz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: csu.gov.cz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 10:02:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: geodata.csu.gov.cz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 00:44:41 2027 GMT\n  hsts: true\n  hsts_max_age: 157680000\n- host: data.csu.gov.cz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 11:30:30 2027 GMT\n  hsts: true\n  hsts_max_age: 157680000\ndomains:\n- domain: csu.gov.cz\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/csu-gov-cz/security/csu-gov-cz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Government
- Statistics
- Open Data
- Czech Republic
- JSON-stat
- Public Sector
---
