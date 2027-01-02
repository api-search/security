---
api_specs:
- filename: mailbox-org-openapi-generated.yml
  format: yaml
  label: mailbox.org API
  slug: mailbox-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailbox-org/openapi/_ae-authored/mailbox-org-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:mail@heinlein-support.de"
  - 0 issue "letsencrypt.org"
  - 0 issue "swisssign.com"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:security@heinlein-support.de"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: mailbox.org
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: May 19 23:59:59 2027 GMT
  host: mailbox.org
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    alpn:
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 19 23:59:59 2027 GMT
  host: api.mailbox.org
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
name: mailbox.org Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for mailbox.org, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: mailbox.org
provider_slug: mailbox-org
slug: mailbox-org-domain-security
source_filename: mailbox-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mailbox.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: api.mailbox.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mailbox.org\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:mail@heinlein-support.de\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"swisssign.com\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:security@heinlein-support.de\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mailbox-org/security/mailbox-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Email
- Collaboration
- Privacy
- GDPR
- German
---
