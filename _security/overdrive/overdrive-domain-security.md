---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org; validationmethods=dns-01,http-01"
  - 0 issue "globalsign.com; validationmethods=dns-01"
  - 0 issue "cloudflare.com; validationmethods=http-01"
  - 0 issue "pki.goog; validationmethods=dns-01,http-01"
  - 0 issue "amazon.com; validationmethods=http-01"
  - 0 issue "amazontrust.com; validationmethods=http-01"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: overdrive.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jan 31 17:15:59 2027 GMT
  host: www.overdrive.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 16:30:58 2027 GMT
  host: developer.overdrive.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 19:08:27 2027 GMT
  host: api.overdrive.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OverDrive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OverDrive, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OverDrive
provider_slug: overdrive
slug: overdrive-domain-security
source_filename: overdrive-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.overdrive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 17:15:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.overdrive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 16:30:58 2027 GMT\n  hsts: false\n- host: api.overdrive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 21 19:08:27 2027 GMT\n  hsts: null\ndomains:\n- domain: overdrive.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org; validationmethods=dns-01,http-01\"\n  - 0 issue \"globalsign.com; validationmethods=dns-01\"\n  - 0 issue \"cloudflare.com; validationmethods=http-01\"\n  - 0 issue \"pki.goog; validationmethods=dns-01,http-01\"\n  - 0 issue \"amazon.com; validationmethods=http-01\"\
  \n  - 0 issue \"amazontrust.com; validationmethods=http-01\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/overdrive/security/overdrive-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Books
- Library
- Ebooks
- Audiobooks
- Digital Media
- Publishing
- Education
- Reading
- Circulation
---
