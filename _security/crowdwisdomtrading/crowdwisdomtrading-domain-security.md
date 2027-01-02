---
api_specs:
- filename: crowdwisdomtrading-account-api-openapi.yml
  format: yaml
  label: CrowdWisdom Signals API Account API
  slug: crowdwisdomtrading-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crowdwisdomtrading/openapi/crowdwisdomtrading-account-api-openapi.yml
- filename: crowdwisdomtrading-health-api-openapi.yml
  format: yaml
  label: CrowdWisdom Signals API Health API
  slug: crowdwisdomtrading-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crowdwisdomtrading/openapi/crowdwisdomtrading-health-api-openapi.yml
- filename: crowdwisdomtrading-signals-api-openapi.yml
  format: yaml
  label: CrowdWisdom Signals API Signals API
  slug: crowdwisdomtrading-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crowdwisdomtrading/openapi/crowdwisdomtrading-signals-api-openapi.yml
- filename: crowdwisdomtrading-socialmap-api-openapi.yml
  format: yaml
  label: CrowdWisdom Signals API Socialmap API
  slug: crowdwisdomtrading-socialmap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crowdwisdomtrading/openapi/crowdwisdomtrading-socialmap-api-openapi.yml
- filename: crowdwisdomtrading-socialmap-preview-api-openapi.yml
  format: yaml
  label: CrowdWisdom Signals API Socialmap Preview API
  slug: crowdwisdomtrading-socialmap-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crowdwisdomtrading/openapi/crowdwisdomtrading-socialmap-preview-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: crowdwisdomtrading.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 21:14:05 2027 GMT
  host: www.crowdwisdomtrading.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 10:29:43 2027 GMT
  host: api.crowdwisdomtrading.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CrowdWisdom Signals API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CrowdWisdom Signals API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: CrowdWisdom Signals API
provider_slug: crowdwisdomtrading
slug: crowdwisdomtrading-domain-security
source_filename: crowdwisdomtrading-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.crowdwisdomtrading.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 21:14:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.crowdwisdomtrading.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 10:29:43 2027 GMT\n  hsts: null\ndomains:\n- domain: crowdwisdomtrading.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crowdwisdomtrading/security/crowdwisdomtrading-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Finance
- Trading
- Signals
- B2B
---
