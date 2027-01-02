---
api_specs:
- filename: apiida-alarms-api-openapi.yml
  format: yaml
  label: APIIDA Alarms API
  slug: apiida-alarms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiida/openapi/apiida-alarms-api-openapi.yml
- filename: apiida-gateways-api-openapi.yml
  format: yaml
  label: APIIDA Gateways API
  slug: apiida-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiida/openapi/apiida-gateways-api-openapi.yml
- filename: apiida-monitoring-api-openapi.yml
  format: yaml
  label: APIIDA Monitoring API
  slug: apiida-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiida/openapi/apiida-monitoring-api-openapi.yml
- filename: apiida-versions-api-openapi.yml
  format: yaml
  label: APIIDA Versions API
  slug: apiida-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiida/openapi/apiida-versions-api-openapi.yml
- filename: apiida-apis-api-openapi.yml
  format: yaml
  label: APIIDA APIS API
  slug: apiida-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiida/openapi/apiida-apis-api-openapi.yml
- filename: apiida-deployments-api-openapi.yml
  format: yaml
  label: APIIDA Deployments API
  slug: apiida-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiida/openapi/apiida-deployments-api-openapi.yml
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
  domain: apiida.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- host: apiida.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1130)'
- host: api.apiida.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1130)'
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: APIIDA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for APIIDA, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: APIIDA
provider_slug: apiida
slug: apiida-domain-security
source_filename: apiida-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apiida.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has\n    expired (_ssl.c:1130)'\n  hsts: null\n- host: api.apiida.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has\n    expired (_ssl.c:1130)'\n  hsts: null\ndomains:\n- domain: apiida.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apiida/security/apiida-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- API Gateway
- API Management
- Federated API Management
- Governance
- Layer-7
---
