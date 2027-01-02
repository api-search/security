---
api_specs:
- filename: orange-health-orders-api-openapi.yml
  format: yaml
  label: Orange Health Orders API
  slug: orange-health-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orange-health/openapi/orange-health-orders-api-openapi.yml
- filename: orange-health-results-api-openapi.yml
  format: yaml
  label: Orange Health Results API
  slug: orange-health-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orange-health/openapi/orange-health-results-api-openapi.yml
- filename: orange-health-serviceability-api-openapi.yml
  format: yaml
  label: Orange Health Serviceability API
  slug: orange-health-serviceability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orange-health/openapi/orange-health-serviceability-api-openapi.yml
- filename: orange-health-orange-health-partner-api-api-openapi.yml
  format: yaml
  label: Orange Health Orange Health Partner API
  slug: orange-health-orange-health-partner-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orange-health/openapi/orange-health-orange-health-partner-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 iodef "mailto:secure@orangehealth.in"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: orangehealth.in
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apiary.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: May 29 02:27:12 2027 GMT
  host: www.orangehealth.in
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: orangehealth.docs.apiary.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 30 00:14:27 2027 GMT
  host: partner-api.orangehealth.in
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Orange Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Orange Health, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Orange Health
provider_slug: orange-health
slug: orange-health-domain-security
source_filename: orange-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.orangehealth.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 02:27:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: orangehealth.docs.apiary.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: null\n- host: partner-api.orangehealth.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 30 00:14:27 2027 GMT\n  hsts: null\ndomains:\n- domain: orangehealth.in\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 iodef \"mailto:secure@orangehealth.in\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: apiary.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/orange-health/security/orange-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Mobile
- Healthcare
- Diagnostics
- Lab Testing
- Home Collection
- Webhook
- India
---
