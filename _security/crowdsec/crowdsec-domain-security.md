---
api_specs:
- filename: crowdsec-allow-lists-api-openapi.yml
  format: yaml
  label: Crowdsec Allow Lists API
  slug: crowdsec-allow-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crowdsec/openapi/crowdsec-allow-lists-api-openapi.yml
- filename: crowdsec-blocklists-api-openapi.yml
  format: yaml
  label: Crowdsec Blocklists API
  slug: crowdsec-blocklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crowdsec/openapi/crowdsec-blocklists-api-openapi.yml
- filename: crowdsec-cves-api-openapi.yml
  format: yaml
  label: Crowdsec CVEs API
  slug: crowdsec-cves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crowdsec/openapi/crowdsec-cves-api-openapi.yml
- filename: crowdsec-hub-api-openapi.yml
  format: yaml
  label: Crowdsec Hub API
  slug: crowdsec-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crowdsec/openapi/crowdsec-hub-api-openapi.yml
- filename: crowdsec-info-api-openapi.yml
  format: yaml
  label: Crowdsec Info API
  slug: crowdsec-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crowdsec/openapi/crowdsec-info-api-openapi.yml
- filename: crowdsec-integrations-api-openapi.yml
  format: yaml
  label: Crowdsec Integrations API
  slug: crowdsec-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crowdsec/openapi/crowdsec-integrations-api-openapi.yml
- filename: crowdsec-metrics-api-openapi.yml
  format: yaml
  label: Crowdsec Metrics API
  slug: crowdsec-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crowdsec/openapi/crowdsec-metrics-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: crowdsec.net
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar  1 19:35:44 2027 GMT
  host: www.crowdsec.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  4 13:44:42 2027 GMT
  host: docs.crowdsec.net
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: api.crowdsec.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Crowdsec Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crowdsec, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Crowdsec
provider_slug: crowdsec
slug: crowdsec-domain-security
source_filename: crowdsec-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.crowdsec.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 19:35:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.crowdsec.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  4 13:44:42 2027 GMT\n  hsts: false\n- host: api.crowdsec.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: crowdsec.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n \
  \ dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crowdsec/security/crowdsec-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Security
- Threat Intelligence
- Open Source
- Community
- Automation
- CrowdSec
---
