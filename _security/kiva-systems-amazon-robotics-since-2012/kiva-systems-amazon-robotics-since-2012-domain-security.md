---
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazon.jobs
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 23:59:59 2027 GMT
  host: www.amazon.jobs
  hsts: true
  hsts_max_age: 47474747
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kiva Systems (Amazon Robotics since 2012) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kiva Systems (Amazon Robotics since 2012), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kiva Systems (Amazon Robotics since 2012)
provider_slug: kiva-systems-amazon-robotics-since-2012
slug: kiva-systems-amazon-robotics-since-2012-domain-security
source_filename: kiva-systems-amazon-robotics-since-2012-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.amazon.jobs\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47474747\ndomains:\n- domain: amazon.jobs\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kiva-systems-amazon-robotics-since-2012/security/kiva-systems-amazon-robotics-since-2012-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Physical AI
- Robotics
- Warehouse Automation
- Fulfillment
- Logistics
- Acquisition
- Amazon
---
