---
api_specs:
- filename: claim-md-claim-status-api-openapi.yml
  format: yaml
  label: Claim.MD Claim Status API
  slug: claim-md-claim-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claim-md/openapi/claim-md-claim-status-api-openapi.yml
- filename: claim-md-claims-api-openapi.yml
  format: yaml
  label: Claim.MD Claims API
  slug: claim-md-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claim-md/openapi/claim-md-claims-api-openapi.yml
- filename: claim-md-eligibility-api-openapi.yml
  format: yaml
  label: Claim.MD Eligibility API
  slug: claim-md-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claim-md/openapi/claim-md-eligibility-api-openapi.yml
- filename: claim-md-era-api-openapi.yml
  format: yaml
  label: Claim.MD ERA API
  slug: claim-md-era-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claim-md/openapi/claim-md-era-api-openapi.yml
- filename: claim-md-reference-api-openapi.yml
  format: yaml
  label: Claim.MD Reference API
  slug: claim-md-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claim-md/openapi/claim-md-reference-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: claim.md
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - stripe
hosts:
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: www.claim.md
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 07:55:39 2027 GMT
  host: docs.claim.md
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 23 23:59:59 2027 GMT
  host: svc.claim.md
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Claim.MD Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Claim.MD, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Claim.MD
provider_slug: claim-md
slug: claim-md-domain-security
source_filename: claim-md-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.claim.md\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: false\n- host: docs.claim.md\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 07:55:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: svc.claim.md\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: claim.md\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  -\
  \ stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/claim-md/security/claim-md-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Healthcare
- Medical Claims
- Clearinghouse
- EDI
- X12
- Revenue Cycle
- Health Insurance
---
