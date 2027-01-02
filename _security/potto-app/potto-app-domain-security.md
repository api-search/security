---
api_specs:
- filename: potto-app-journeys-api-openapi.yml
  format: yaml
  label: Potto Journeys API
  slug: potto-app-journeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-journeys-api-openapi.yml
- filename: potto-app-learnables-api-openapi.yml
  format: yaml
  label: Potto Learnables API
  slug: potto-app-learnables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-learnables-api-openapi.yml
- filename: potto-app-learning-api-openapi.yml
  format: yaml
  label: Potto Learning API
  slug: potto-app-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-learning-api-openapi.yml
- filename: potto-app-lessons-api-openapi.yml
  format: yaml
  label: Potto Lessons API
  slug: potto-app-lessons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-lessons-api-openapi.yml
- filename: potto-app-potto-japan-agent-api-api-openapi.yml
  format: yaml
  label: Potto Potto Japan Agent API
  slug: potto-app-potto-japan-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-potto-japan-agent-api-api-openapi.yml
- filename: potto-app-worlds-api-openapi.yml
  format: yaml
  label: Potto Worlds API
  slug: potto-app-worlds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-worlds-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: potto.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cloudfunctions.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 16:37:11 2027 GMT
  host: potto.app
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:34:45 2027 GMT
  host: us-central1-pottojapan.cloudfunctions.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Potto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Potto, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Potto
provider_slug: potto-app
slug: potto-app-domain-security
source_filename: potto-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: potto.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 16:37:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: us-central1-pottojapan.cloudfunctions.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:34:45 2027 GMT\n  hsts: null\ndomains:\n- domain: potto.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cloudfunctions.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/potto-app/security/potto-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Language Learning
- Japanese
- Education
- Mobile App
- Culture
---
