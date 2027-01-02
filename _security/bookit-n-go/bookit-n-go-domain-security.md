---
api_specs:
- filename: bookit-n-go-agent-api-openapi.yml
  format: yaml
  label: Bookit N Go Agent API
  slug: bookit-n-go-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookit-n-go/openapi/bookit-n-go-agent-api-openapi.yml
- filename: bookit-n-go-flights-api-openapi.yml
  format: yaml
  label: Bookit N Go Flights API
  slug: bookit-n-go-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookit-n-go/openapi/bookit-n-go-flights-api-openapi.yml
- filename: bookit-n-go-hotels-api-openapi.yml
  format: yaml
  label: Bookit N Go Hotels API
  slug: bookit-n-go-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookit-n-go/openapi/bookit-n-go-hotels-api-openapi.yml
- filename: bookit-n-go-travelers-api-openapi.yml
  format: yaml
  label: Bookit N Go Travelers API
  slug: bookit-n-go-travelers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookit-n-go/openapi/bookit-n-go-travelers-api-openapi.yml
- filename: bookit-n-go-trips-api-openapi.yml
  format: yaml
  label: Bookit N Go Trips API
  slug: bookit-n-go-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookit-n-go/openapi/bookit-n-go-trips-api-openapi.yml
- filename: bookit-n-go-webhooks-api-openapi.yml
  format: yaml
  label: Bookit N Go Webhooks API
  slug: bookit-n-go-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookit-n-go/openapi/bookit-n-go-webhooks-api-openapi.yml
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
  domain: bookitngo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Feb  4 21:09:13 2027 GMT
  host: www.bookitngo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 05:06:38 2027 GMT
  host: developers.bookitngo.com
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
name: Bookit N Go Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bookit N Go, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bookit N Go
provider_slug: bookit-n-go
slug: bookit-n-go-domain-security
source_filename: bookit-n-go-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bookitngo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 21:09:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.bookitngo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 05:06:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: bookitngo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bookit-n-go/security/bookit-n-go-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Travel
- Software-as-a-Service
- Artificial Intelligence
- White Label
- B2B
---
