# athena-config

Stand-in for the bank's `ai-platform-athena-config`. It holds the Cloud Run manifests that the
deploy pipeline applies, one folder per environment and one subfolder per agent.

```
athena-config/
└── cloudrun-athena-dev/
    ├── env.conf               environment settings that the pipeline scripts read
    └── ct-test-agent/
        └── service.yaml       the test agent's Cloud Run manifest (dev)
```

- The image in `service.yaml` changes only through an image PR from the build pipeline. That PR
  pins the digest that Control Tower recorded.
- A merge here starts the deploy pipeline. The pipeline asks the Control Tower gate first.
- Moved from `cimb-bank-pt/cloudrun-athena-dev` (commit `432c28a`). The manifest started as a
  copy of the greeter2 manifest.
