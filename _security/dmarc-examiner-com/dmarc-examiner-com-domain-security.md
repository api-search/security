---
api_specs:
- filename: dmarc-examiner-com-alerts-api-openapi.yml
  format: yaml
  label: DMARC Examiner Alerts API
  slug: dmarc-examiner-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dmarc-examiner-com/openapi/dmarc-examiner-com-alerts-api-openapi.yml
- filename: dmarc-examiner-com-domains-api-openapi.yml
  format: yaml
  label: DMARC Examiner Domains API
  slug: dmarc-examiner-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dmarc-examiner-com/openapi/dmarc-examiner-com-domains-api-openapi.yml
- filename: dmarc-examiner-com-forensic-reports-api-openapi.yml
  format: yaml
  label: DMARC Examiner Forensic Reports API
  slug: dmarc-examiner-com-forensic-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dmarc-examiner-com/openapi/dmarc-examiner-com-forensic-reports-api-openapi.yml
- filename: dmarc-examiner-com-reports-api-openapi.yml
  format: yaml
  label: DMARC Examiner Reports API
  slug: dmarc-examiner-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dmarc-examiner-com/openapi/dmarc-examiner-com-reports-api-openapi.yml
- filename: dmarc-examiner-com-tools-api-openapi.yml
  format: yaml
  label: DMARC Examiner Tools API
  slug: dmarc-examiner-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dmarc-examiner-com/openapi/dmarc-examiner-com-tools-api-openapi.yml
- filename: dmarc-examiner-com-webhooks-api-openapi.yml
  format: yaml
  label: DMARC Examiner Webhooks API
  slug: dmarc-examiner-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dmarc-examiner-com/openapi/dmarc-examiner-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dmarc-examiner.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 02:02:45 2027 GMT
  host: dmarc-examiner.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 02:02:45 2027 GMT
  host: api.dmarc-examiner.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DMARC Examiner Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DMARC Examiner, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DMARC Examiner
provider_slug: dmarc-examiner-com
slug: dmarc-examiner-com-domain-security
source_filename: dmarc-examiner-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dmarc-examiner.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 02:02:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.dmarc-examiner.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 02:02:45 2027 GMT\n  hsts: null\ndomains:\n- domain: dmarc-examiner.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dmarc-examiner-com/security/dmarc-examiner-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email Security
- DMARC
- SPF
- DKIM
- Anti-Phishing
- Monitoring
---
