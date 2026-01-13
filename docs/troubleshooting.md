# Troubleshooting

This page collects common issues when running `mesh-cli` against a Mesh API implementation.

## Too many open files (ulimit)

If you see an error similar to:
- `socket: too many open files`

Increase the open file descriptor limit before running checks:

```bash
ulimit -n 10000
