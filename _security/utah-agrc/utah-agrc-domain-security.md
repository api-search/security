---
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "sectigo.com"
  - 128 issue "letsencrypt.org"
  - 128 issuewild "ssl.com"
  - 128 iodef "mailto:prodhosting@utah.gov"
  - 128 issuewild "amazon.com"
  - 128 issuewild "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: utah.gov
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - cisco
  - github
  - google
  - microsoft
hosts:
- cert_expires: Jan 25 03:55:30 2027 GMT
  host: api.mapserv.utah.gov
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Utah AGRC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Utah AGRC, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Utah AGRC
provider_slug: utah-agrc
slug: utah-agrc-domain-security
source_filename: utah-agrc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api.mapserv.utah.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 03:55:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: utah.gov\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 128 issue \"sectigo.com\"\n  - 128 issue \"letsencrypt.org\"\n  - 128 issuewild \"ssl.com\"\n  - 128 iodef \"mailto:prodhosting@utah.gov\"\n  - 128 issuewild \"amazon.com\"\n  - 128 issuewild \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - github\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/utah-agrc/security/utah-agrc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Geocoding
- Public APIs
---
