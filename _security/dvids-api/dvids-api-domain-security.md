---
api_specs:
- filename: dvids-api-asset-api-openapi.yml
  format: yaml
  label: DVIDS API Asset API
  slug: dvids-api-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dvids-api/openapi/dvids-api-asset-api-openapi.yml
- filename: dvids-api-search-api-openapi.yml
  format: yaml
  label: DVIDS API Search API
  slug: dvids-api-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dvids-api/openapi/dvids-api-search-api-openapi.yml
- filename: dvids-api-unit-api-openapi.yml
  format: yaml
  label: DVIDS API Unit API
  slug: dvids-api-unit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dvids-api/openapi/dvids-api-unit-api-openapi.yml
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
  dnssec_validated: true
  domain: dvidshub.net
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: www.dvidshub.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 23:59:59 2027 GMT
  host: api.dvidshub.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DVIDS API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DVIDS API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: DVIDS API
provider_slug: dvids-api
slug: dvids-api-domain-security
source_filename: dvids-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dvidshub.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.dvidshub.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: dvidshub.net\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dvids-api/security/dvids-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Media
- Defense
- Government
- Search
---
