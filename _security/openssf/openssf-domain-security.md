---
api_specs:
- filename: openssf-projects-api-openapi.yml
  format: yaml
  label: OpenSSF Projects API
  slug: openssf-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openssf/openapi/openssf-projects-api-openapi.yml
- filename: openssf-query-api-openapi.yml
  format: yaml
  label: OpenSSF Query API
  slug: openssf-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openssf/openapi/openssf-query-api-openapi.yml
- filename: openssf-querybatch-api-openapi.yml
  format: yaml
  label: OpenSSF Querybatch API
  slug: openssf-querybatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openssf/openapi/openssf-querybatch-api-openapi.yml
- filename: openssf-v1experimental-api-openapi.yml
  format: yaml
  label: OpenSSF V1experimental API
  slug: openssf-v1experimental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openssf/openapi/openssf-v1experimental-api-openapi.yml
- filename: openssf-vulns-api-openapi.yml
  format: yaml
  label: OpenSSF Vulns API
  slug: openssf-vulns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openssf/openapi/openssf-vulns-api-openapi.yml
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
  domain: openssf.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:security@sigstore.dev"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sigstore.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 06:24:10 2027 GMT
  host: openssf.org
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 11:03:45 2027 GMT
  host: www.sigstore.dev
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
- cert_expires: Feb 12 15:00:26 2027 GMT
  host: rekor.sigstore.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OpenSSF Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenSSF, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OpenSSF
provider_slug: openssf
slug: openssf-domain-security
source_filename: openssf-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openssf.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 06:24:10 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: www.sigstore.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 11:03:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: rekor.sigstore.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:00:26 2027 GMT\n  hsts: false\ndomains:\n- domain: openssf.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: sigstore.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:security@sigstore.dev\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openssf/security/openssf-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Linux Foundation
- Open Source
- Security
- Supply Chain
- Vulnerabilities
---
