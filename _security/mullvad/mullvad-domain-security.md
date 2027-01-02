---
api_specs:
- filename: mullvad-openapi-generated.yml
  format: yaml
  label: Mullvad VPN API
  slug: mullvad-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mullvad/openapi/_ae-authored/mullvad-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "letsencrypt.org"
  - 128 issuewild "letsencrypt.org"
  - 128 iodef "mailto:support@mullvadvpn.net"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: mullvad.net
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar  7 08:29:23 2027 GMT
  host: mullvad.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 09:26:01 2027 GMT
  host: am.i.mullvad.net
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Mullvad VPN Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mullvad VPN, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Mullvad VPN
provider_slug: mullvad
slug: mullvad-domain-security
source_filename: mullvad-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mullvad.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 08:29:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: am.i.mullvad.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 09:26:01 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: mullvad.net\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 128 issue \"letsencrypt.org\"\n  - 128 issuewild \"letsencrypt.org\"\n  - 128 iodef \"mailto:support@mullvadvpn.net\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mullvad/security/mullvad-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- VPN
- Privacy
- Open Source
- Security
---
