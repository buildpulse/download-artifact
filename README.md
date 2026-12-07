# buildpulse/download-artifact

Download artifacts uploaded with [`buildpulse/upload-artifact`](https://github.com/buildpulse/upload-artifact).
A drop-in for `actions/download-artifact` on [BuildPulse runners](https://buildpulse.io/runners).

```yaml
- uses: buildpulse/download-artifact@v1
  with:
    name: dist
    path: dist/
```

Inputs: `name`, `artifact-ids`, `path`, `pattern`, `merge-multiple`, `repository`, `run-id`
(`github-token` is accepted and not needed). Output: `download-path`. Downloading from
another run or repository of your organization needs `run-id` and `repository`, no token.

Runs on BuildPulse runners only. Docs: https://buildpulse.io/docs/runners/artifacts.
Code: [buildpulse/artifact](https://github.com/buildpulse/artifact).
