---
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "pki.goog"
  - 0 iodef "mailto:ops+dns@clearbit.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: clearbit.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - docusign
  - google
  - hubspot
  - microsoft
  - notion
hosts:
- cert_expires: Jun  6 09:38:02 2027 GMT
  host: clearbit.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Clearbit Logo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clearbit Logo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Clearbit Logo
provider_slug: clearbit-logo
slug: clearbit-logo-domain-security
source_filename: clearbit-logo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clearbit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  6 09:38:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: clearbit.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog\"\n  - 0 iodef \"mailto:ops+dns@clearbit.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clearbit-logo/security/clearbit-logo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Business
- Public APIs
---
