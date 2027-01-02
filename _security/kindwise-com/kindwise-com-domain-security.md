---
api_specs:
- filename: kindwise-com-health-assessment-api-openapi.yml
  format: yaml
  label: Kindwise Health Assessment API
  slug: kindwise-com-health-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kindwise-com/openapi/kindwise-com-health-assessment-api-openapi.yml
- filename: kindwise-com-identification-api-openapi.yml
  format: yaml
  label: Kindwise Identification API
  slug: kindwise-com-identification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kindwise-com/openapi/kindwise-com-identification-api-openapi.yml
- filename: kindwise-com-kb-api-openapi.yml
  format: yaml
  label: Kindwise Kb API
  slug: kindwise-com-kb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kindwise-com/openapi/kindwise-com-kb-api-openapi.yml
- filename: kindwise-com-usage-info-api-openapi.yml
  format: yaml
  label: Kindwise Usage Info API
  slug: kindwise-com-usage-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kindwise-com/openapi/kindwise-com-usage-info-api-openapi.yml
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
  domain: kindwise.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: plant.id
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 10:01:57 2027 GMT
  host: kindwise.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 08:23:27 2027 GMT
  host: plant.id
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kindwise Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kindwise, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Kindwise
provider_slug: kindwise-com
slug: kindwise-com-domain-security
source_filename: kindwise-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kindwise.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 10:01:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: plant.id\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 08:23:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kindwise.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: plant.id\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kindwise-com/security/kindwise-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Artificial Intelligence
- Identification
- Plant
- Insect
- Mushroom
- Agriculture
---
