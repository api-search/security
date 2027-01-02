---
api_specs:
- filename: verifyum-com-anchor-api-openapi.yml
  format: yaml
  label: Verifyum Anchor API
  slug: verifyum-com-anchor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyum-com/openapi/verifyum-com-anchor-api-openapi.yml
- filename: verifyum-com-health-api-openapi.yml
  format: yaml
  label: Verifyum Health API
  slug: verifyum-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyum-com/openapi/verifyum-com-health-api-openapi.yml
- filename: verifyum-com-proofs-api-openapi.yml
  format: yaml
  label: Verifyum Proofs API
  slug: verifyum-com-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyum-com/openapi/verifyum-com-proofs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: verifyum.com
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 27 06:15:26 2027 GMT
  host: verifyum.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 06:15:26 2027 GMT
  host: api.verifyum.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Verifyum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Verifyum, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Verifyum
provider_slug: verifyum-com
slug: verifyum-com-domain-security
source_filename: verifyum-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: verifyum.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 06:15:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.verifyum.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 06:15:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: verifyum.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/verifyum-com/security/verifyum-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Blockchain
- File Proof
- Privacy
- Solana
---
