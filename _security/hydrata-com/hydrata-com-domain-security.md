---
api_specs:
- filename: hydrata-com-openapi-generated.yml
  format: yaml
  label: Hydrata API
  slug: hydrata-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydrata-com/openapi/_ae-authored/hydrata-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild ";"
  - 0 iodef "mailto:info@hydrata.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hydrata.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun  3 10:46:19 2027 GMT
  host: hydrata.com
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
name: Hydrata Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hydrata, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Hydrata
provider_slug: hydrata-com
slug: hydrata-com-domain-security
source_filename: hydrata-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hydrata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 10:46:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hydrata.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \";\"\n  - 0 iodef \"mailto:info@hydrata.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hydrata-com/security/hydrata-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- hydraulic
- Verification
- Engineering
- Open Source
- Modeling
---
