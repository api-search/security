---
api_specs:
- filename: leap-labs-com-account-api-openapi.yml
  format: yaml
  label: Leap Laboratories Account API
  slug: leap-labs-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-labs-com/openapi/leap-labs-com-account-api-openapi.yml
- filename: leap-labs-com-api-keys-api-openapi.yml
  format: yaml
  label: Leap Laboratories API Keys API
  slug: leap-labs-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-labs-com/openapi/leap-labs-com-api-keys-api-openapi.yml
- filename: leap-labs-com-auth-api-openapi.yml
  format: yaml
  label: Leap Laboratories Auth API
  slug: leap-labs-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-labs-com/openapi/leap-labs-com-auth-api-openapi.yml
- filename: leap-labs-com-discover-api-openapi.yml
  format: yaml
  label: Leap Laboratories Discover API
  slug: leap-labs-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-labs-com/openapi/leap-labs-com-discover-api-openapi.yml
- filename: leap-labs-com-estimate-api-openapi.yml
  format: yaml
  label: Leap Laboratories Estimate API
  slug: leap-labs-com-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-labs-com/openapi/leap-labs-com-estimate-api-openapi.yml
- filename: leap-labs-com-me-api-openapi.yml
  format: yaml
  label: Leap Laboratories Me API
  slug: leap-labs-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-labs-com/openapi/leap-labs-com-me-api-openapi.yml
- filename: leap-labs-com-plans-api-openapi.yml
  format: yaml
  label: Leap Laboratories Plans API
  slug: leap-labs-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-labs-com/openapi/leap-labs-com-plans-api-openapi.yml
- filename: leap-labs-com-results-api-openapi.yml
  format: yaml
  label: Leap Laboratories Results API
  slug: leap-labs-com-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-labs-com/openapi/leap-labs-com-results-api-openapi.yml
- filename: leap-labs-com-signup-api-openapi.yml
  format: yaml
  label: Leap Laboratories Signup API
  slug: leap-labs-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-labs-com/openapi/leap-labs-com-signup-api-openapi.yml
- filename: leap-labs-com-upload-api-openapi.yml
  format: yaml
  label: Leap Laboratories Upload API
  slug: leap-labs-com-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-labs-com/openapi/leap-labs-com-upload-api-openapi.yml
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
  domain: leap-labs.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 22:56:08 2027 GMT
  host: leap-labs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 23:00:14 2027 GMT
  host: disco.leap-labs.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Leap Laboratories Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Leap Laboratories, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Leap Laboratories
provider_slug: leap-labs-com
slug: leap-labs-com-domain-security
source_filename: leap-labs-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: leap-labs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 22:56:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: disco.leap-labs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:00:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: leap-labs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/leap-labs-com/security/leap-labs-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Data Science
- Machine Learning
- Bioinformatics
- Research
---
