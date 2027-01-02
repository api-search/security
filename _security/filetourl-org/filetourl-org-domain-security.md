---
api_specs:
- filename: filetourl-org-openapi-generated.yml
  format: yaml
  label: FileToUrl.org API
  slug: filetourl-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filetourl-org/openapi/_ae-authored/filetourl-org-openapi-generated.yml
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
  domain: filetourl.org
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
- cert_expires: Mar  9 13:16:21 2027 GMT
  host: filetourl.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FileToUrl.org Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FileToUrl.org, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FileToUrl.org
provider_slug: filetourl-org
slug: filetourl-org-domain-security
source_filename: filetourl-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: filetourl.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 13:16:21 2027 GMT\n  hsts: false\ndomains:\n- domain: filetourl.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/filetourl-org/security/filetourl-org-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- File Sharing
- File Hosting
- File Conversion
- URL Shortening
- Developer API
- Cloud Storage
- Document Sharing
---
