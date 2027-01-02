---
api_specs:
- filename: trustcomponent-com-vat-openapi-generated.yml
  format: yaml
  label: Trust VAT Checker API
  slug: vat-checker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustcomponent-com/openapi/_ae-authored/trustcomponent-com-vat-openapi-generated.yml
- filename: trustcomponent-com-monitoring-openapi-generated.yml
  format: yaml
  label: TrustComponent Monitoring API
  slug: trustmonitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustcomponent-com/openapi/_ae-authored/trustcomponent-com-monitoring-openapi-generated.yml
- filename: trustcomponent-com-analytics-openapi-generated.yml
  format: yaml
  label: TrustAnalytics API
  slug: trustanalytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustcomponent-com/openapi/_ae-authored/trustcomponent-com-analytics-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: trustcomponent.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  2 08:39:37 2027 GMT
  host: www.trustcomponent.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 08:39:37 2027 GMT
  host: docs.trustcomponent.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 19:00:24 2027 GMT
  host: api.trustcomponent.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TrustComponent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TrustComponent, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: TrustComponent
provider_slug: trustcomponent-com
slug: trustcomponent-com-domain-security
source_filename: trustcomponent-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trustcomponent.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 08:39:37 2027 GMT\n  hsts: false\n- host: docs.trustcomponent.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 08:39:37 2027 GMT\n  hsts: false\n- host: api.trustcomponent.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 19:00:24 2027 GMT\n  hsts: null\ndomains:\n- domain: trustcomponent.com\n  dnssec: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trustcomponent-com/security/trustcomponent-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- VAT
- Validation
- EU
- CAPTCHA
- Monitoring
- Analytics
---
