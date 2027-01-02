---
api_specs:
- filename: maven-bio-openapi-generated.yml
  format: yaml
  label: Maven Bio API
  slug: maven-bio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maven-bio/openapi/_ae-authored/maven-bio-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mavenbio.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar  6 10:27:03 2027 GMT
  host: mavenbio.com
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
name: Maven Bio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Maven Bio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Maven Bio
provider_slug: maven-bio
slug: maven-bio-domain-security
source_filename: maven-bio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mavenbio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 10:27:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: mavenbio.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/maven-bio/security/maven-bio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Biopharma
- Live Intelligence
- Clinical Evidence
- Regulatory Monitoring
- Market Access
---
