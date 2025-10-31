# Release & CD (Tags → Artifacts)

Goal: tiny Continuous Delivery. On tag push (e.g., v1.0.0), CI builds a tarball and attaches it to a GitHub Release. Optional manual deploy uploads it to a VM.

## How it works
1) Tag a commit: `git tag vX.Y.Z && git push origin vX.Y.Z`
2) CI builds `geneweb-vX.Y.Z.tgz` + `.sha256`, publishes to **GitHub Releases**
3) (Optional) Manual "Deploy" job (click-to-run) uploads to your VM via SSH

## Verifying a release locally (proxy + gwd)

```bash
# Download from GitHub Releases, then verify:
sha256sum -c geneweb-vX.Y.Z.tgz.sha256
tar -xzf geneweb-vX.Y.Z.tgz
./bin/gwd -bd bases -p 2317 -lang en &

# In another shell (with venv)
BACKEND=ocaml FLASK_PORT=2318 python -m python_app.app &
open http://localhost:2318/test
```

## Environment protection (recommendation)

Use GitHub Environments → production with required reviewers to approve manual deploys.

## Rollback note

Keep previous release tarballs. To revert, deploy the prior tag and/or flip feature flags OFF (see Feature Flags & Rollback).


---

### Finalization (Oct 2025)
- CI/CD pipeline enforces Python quality gates and required tests; golden tests are optional and only run when requested or relevant.
- Deployment notes updated for proxy + GeneWeb ports and admin access.