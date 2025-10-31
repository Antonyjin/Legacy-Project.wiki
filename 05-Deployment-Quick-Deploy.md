# Quick Deploy (Minimal)

Goal: run GeneWeb safely with the fewest moving parts for demo/grades.

## 1) Build once

```bash
git clone https://github.com/geneweb/geneweb.git
cd geneweb
```

Choose one OCaml version and keep it fixed (example: 5.1.1)

```bash
opam switch create . 5.1.1
eval "$(opam env)"
opam install . --deps-only -y
make # or: dune build
```

## 2) Prepare data

```bash
mkdir -p GeneWeb/bases
```

## 3) (Optional) Import a GEDCOM into a demo base

```bash
GeneWeb/gw/ged2gwb input.ged -o GeneWeb/bases/demo
```

## 4) Run locally

```bash
export LC_ALL=C.UTF-8
export TZ=UTC

# macOS (bundled binaries)
GeneWeb/gw/gwd -hd GeneWeb/gw -bd GeneWeb/bases -p 2317 -lang en

# Linux (download binaries first, then)
gw-linux/gw/gwd -hd GeneWeb/gw -bd GeneWeb/bases -p 2317 -lang en
```

Open `http://localhost:2317/test/?m=NG` (or `http://localhost:2317/base/?m=NG`)

## 5) Backup and restore

### Backup

```bash
tar -czf backup-$(date +%F).tgz GeneWeb/bases
```

### Restore

```bash
tar -xzf backup-YYYY-MM-DD.tgz -C .
```

## 6) Quick remote option (no nginx)
- SSH to your VM, run step 4 in tmux/screen, open firewall for the port.
- Or tunnel: ssh -L 2317:127.0.0.1:2317 user@server

## 7) Minimal CI smoke (optional but good)
- Build
- Start gwd on port 2317
- curl http://localhost:2317/ and grep for "GeneWeb"
- (Optional) import tiny GEDCOM, export back, compare with golden

## 8) When to use advanced docs
- Need HTTPS or public access -> use reverse proxy page
- Need auto-start on boot -> use systemd page
- Need stricter security -> use hardening page

---

### Finalization (Oct 2025)
- Quick deploy includes Python proxy (2318) with `/admin` passthrough, gwd (2317), gwsetup (2316).
- Security notes: do not expose `gwsetup` publicly; restrict by IP or tunnel; place `gwd` behind a reverse proxy with HTTPS if internet-facing.
