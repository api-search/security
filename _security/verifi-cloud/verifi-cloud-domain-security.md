---
api_specs:
- filename: verifi-cloud-service-api-openapi.yml
  format: yaml
  label: Verifi Service API
  slug: verifi-cloud-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifi-cloud/openapi/verifi-cloud-service-api-openapi.yml
- filename: verifi-cloud-verify-api-openapi.yml
  format: yaml
  label: Verifi Verify API
  slug: verifi-cloud-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifi-cloud/openapi/verifi-cloud-verify-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: verifi.cloud
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 19 19:24:06 2027 GMT
  host: verifi.cloud
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Verifi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Verifi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Verifi
provider_slug: verifi-cloud
slug: verifi-cloud-domain-security
source_filename: verifi-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: verifi.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 19:24:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: verifi.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/verifi-cloud/security/verifi-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Human-in-the-loop
- Decision-Making
- Platform
---
