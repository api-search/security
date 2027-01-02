---
api_specs:
- filename: misp-agent-threat-rule-api-openapi.yml
  format: yaml
  label: MISP Agent Threat Rule API
  slug: misp-agent-threat-rule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/misp/openapi/misp-agent-threat-rule-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: misp-project.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 03:40:20 2027 GMT
  host: www.misp-project.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MISP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MISP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: MISP
provider_slug: misp
slug: misp-domain-security
source_filename: misp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.misp-project.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 03:40:20 2027 GMT\n  hsts: false\ndomains:\n- domain: misp-project.org\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/misp/security/misp-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Open Source
- Threat Intelligence
- Community
- Security
- Collaboration
- Company
---
