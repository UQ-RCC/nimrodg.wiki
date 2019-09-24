# Nimrod/G Portal API

- `getexperiments`
  - `nimrod portalapi getexperiments`
- `getresources`
  - `nimrod portalapi getresources`
- `addexperiment`
  - `nimrod portalapi addexperiment <expname>`
  - Pass the planfile to `stdin`
- `addjobs`
  - `nimrod portalapi addjobs <expname>`
  - Pass the JSON configuration into `stdin`
- `deleteexperiment`
  - `nimrod portalapi deleteexperiment <expname>`
- `addresource`
  - `nimrod portalapi addresource <root-name> <type> [<amqpUri> [<amqpCert> [<amqpNoVerifyPeer> [<amqpNoVerifyHost> [<txUri> [<txCert> [<txNoVerifyPeer> [<txNoVerifyHost>]]]]]]]]`
  - Pass the configuration JSON into `stdin`
- `deleteresource`
  - `nimrod portalapi deleteresource <root-name>`
- `master`
  - Just use `nimrod master`
- `assign`
  - `nimrod portalapi assign <resource> <exp>`
- `unassign`
  - `nimrod portalapi unassign <resource> <exp>`
- `getassignments`
  - `nimrod portalapi getassignments <exp>`
- `compile`
  - `nimrod portalapi compile`
  - Pass the planfile to stdin
- `getresourceagents`
  - `nimrod portalapi getresourceagents <resource>`
- `getprocess`
  - `nimrod portalapi checkprocess [pid0 [pid1 [pid2...]]]`
```bash
$ nimrod portalapi checkprocess 1 352 570 879584
pid,alive
1,1
352,1
570,1
879584,0

```