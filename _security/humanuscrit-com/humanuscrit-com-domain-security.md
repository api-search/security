---
api_specs:
- filename: humanuscrit-com-humanuscrit-happ-api-api-openapi.yml
  format: yaml
  label: Humanuscrit Humanuscrit HAPP API
  slug: humanuscrit-com-humanuscrit-happ-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanuscrit-com/openapi/humanuscrit-com-humanuscrit-happ-api-api-openapi.yml
- filename: humanuscrit-com-payment-api-openapi.yml
  format: yaml
  label: Humanuscrit Payment API
  slug: humanuscrit-com-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanuscrit-com/openapi/humanuscrit-com-payment-api-openapi.yml
- filename: humanuscrit-com-stats-api-openapi.yml
  format: yaml
  label: Humanuscrit Stats API
  slug: humanuscrit-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanuscrit-com/openapi/humanuscrit-com-stats-api-openapi.yml
- filename: humanuscrit-com-status-api-openapi.yml
  format: yaml
  label: Humanuscrit Status API
  slug: humanuscrit-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanuscrit-com/openapi/humanuscrit-com-status-api-openapi.yml
- filename: humanuscrit-com-submit-api-openapi.yml
  format: yaml
  label: Humanuscrit Submit API
  slug: humanuscrit-com-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanuscrit-com/openapi/humanuscrit-com-submit-api-openapi.yml
- filename: humanuscrit-com-support-api-openapi.yml
  format: yaml
  label: Humanuscrit Support API
  slug: humanuscrit-com-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanuscrit-com/openapi/humanuscrit-com-support-api-openapi.yml
- filename: humanuscrit-com-via-api-openapi.yml
  format: yaml
  label: Humanuscrit Via API
  slug: humanuscrit-com-via-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanuscrit-com/openapi/humanuscrit-com-via-api-openapi.yml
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
  domain: humanuscrit.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  2 03:38:19 2027 GMT
  host: humanuscrit.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 08:47:24 2027 GMT
  host: api.humanuscrit.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Humanuscrit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Humanuscrit, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Humanuscrit
provider_slug: humanuscrit-com
slug: humanuscrit-com-domain-security
source_filename: humanuscrit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: humanuscrit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 03:38:19 2027 GMT\n  hsts: false\n- host: api.humanuscrit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 08:47:24 2027 GMT\n  hsts: null\ndomains:\n- domain: humanuscrit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/humanuscrit-com/security/humanuscrit-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Publishing
- Literature
- French
- AI-generated
- Independent
---
