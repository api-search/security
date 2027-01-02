---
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
  dnssec: false
  domain: gnu.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.gnu.org
  https: false
  https_record:
    present: false
- host: git.savannah.gnu.org
  https: false
  https_record:
    present: false
- host: ftp.gnu.org
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bash Shell Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bash Shell, probed live across 3 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bash Shell
provider_slug: bash
slug: bash-domain-security
source_filename: bash-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gnu.org\n  https_record:\n    present: false\n  https: false\n- host: git.savannah.gnu.org\n  https_record:\n    present: false\n  https: false\n- host: ftp.gnu.org\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: gnu.org\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bash/security/bash-domain-security.yml
summary_line: DMARC
tags:
- Automation
- Bash
- Command Line
- DevOps
- Linux
- Scripting
- Shell
- Unix
---
