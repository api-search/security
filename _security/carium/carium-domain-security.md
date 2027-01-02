---
api_specs:
- filename: carium-caredb-api-openapi.yml
  format: yaml
  label: Carium Caredb API
  slug: carium-caredb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carium/openapi/carium-caredb-api-openapi.yml
- filename: carium-carium-api-api-openapi.yml
  format: yaml
  label: Carium Carium API
  slug: carium-carium-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carium/openapi/carium-carium-api-api-openapi.yml
- filename: carium-carium-inc-api-openapi.yml
  format: yaml
  label: Carium Carium Inc API
  slug: carium-carium-inc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carium/openapi/carium-carium-inc-api-openapi.yml
- filename: carium-identity-api-openapi.yml
  format: yaml
  label: Carium Identity API
  slug: carium-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carium/openapi/carium-identity-api-openapi.yml
- filename: carium-lachesis-api-openapi.yml
  format: yaml
  label: Carium Lachesis API
  slug: carium-lachesis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carium/openapi/carium-lachesis-api-openapi.yml
- filename: carium-overlord-api-openapi.yml
  format: yaml
  label: Carium Overlord API
  slug: carium-overlord-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carium/openapi/carium-overlord-api-openapi.yml
- filename: carium-showboat-api-openapi.yml
  format: yaml
  label: Carium Showboat API
  slug: carium-showboat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carium/openapi/carium-showboat-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: carium.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May  2 23:59:59 2027 GMT
  host: www.carium.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  6 23:59:59 2027 GMT
  host: developers.carium.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 23:59:59 2027 GMT
  host: api.carium.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Carium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Carium, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Carium
provider_slug: carium
slug: carium-domain-security
source_filename: carium-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.carium.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: developers.carium.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: null\n- host: api.carium.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: carium.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/carium/security/carium-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Virtual Care
- Remote Monitoring
- Patient Engagement
- Health Tech
- Company
---
