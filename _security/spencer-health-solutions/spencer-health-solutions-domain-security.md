---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spencerhealthsolutions.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - microsoft
hosts:
- cert_expires: Mar 11 02:50:31 2027 GMT
  host: spencerhealthsolutions.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spencer Health Solutions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spencer Health Solutions, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Spencer Health Solutions
provider_slug: spencer-health-solutions
slug: spencer-health-solutions-domain-security
source_filename: spencer-health-solutions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spencerhealthsolutions.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 02:50:31 2027 GMT\n  hsts: false\ndomains:\n- domain: spencerhealthsolutions.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spencer-health-solutions/security/spencer-health-solutions-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Health
- Healthcare
- Medication Management
- Medication Adherence
- Medical Devices
- Digital Health
- Telehealth
- Remote Patient Monitoring
- Clinical Trials
- Patient Engagement
- Care Management
- Real-World Data
---
