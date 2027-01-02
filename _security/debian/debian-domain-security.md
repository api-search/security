---
api_specs:
- filename: debian-bugs-api-openapi.yml
  format: yaml
  label: Debian Bugs API
  slug: debian-bugs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debian/openapi/debian-bugs-api-openapi.yml
- filename: debian-maintainers-api-openapi.yml
  format: yaml
  label: Debian Maintainers API
  slug: debian-maintainers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debian/openapi/debian-maintainers-api-openapi.yml
- filename: debian-reproducibility-api-openapi.yml
  format: yaml
  label: Debian Reproducibility API
  slug: debian-reproducibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debian/openapi/debian-reproducibility-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 128 issuewild ";"
  - 0 iodef "mailto:dsa@debian.org"
  - 128 issue "letsencrypt.org;validationmethods=dns-01;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/346607"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: debian.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 00:16:06 2027 GMT
  host: www.debian.org
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 00:25:28 2027 GMT
  host: sources.debian.org
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 00:12:21 2027 GMT
  host: bugs.debian.org
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Debian Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Debian, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Debian
provider_slug: debian
slug: debian-domain-security
source_filename: debian-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.debian.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 00:16:06 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: sources.debian.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 00:25:28 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: bugs.debian.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 00:12:21 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: debian.org\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 128 issuewild \";\"\n  - 0 iodef \"mailto:dsa@debian.org\"\n  - 128 issue \"letsencrypt.org;validationmethods=dns-01;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/346607\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  -\
  \ google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/debian/security/debian-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Bug Tracker
- Debian
- Linux
- Open Source
- Operating System
- Package Management
- Source Code
---
