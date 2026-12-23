# TOPOS model files (mirror)

Unmodified copies of the two released TOPOS checkpoints, kept here so installs do not depend on Google Drive's download limits.

TOPOS makes a 3D head with fixed topology from a single picture. It is the work of Bojun Xiong, Zoubin Bi and co-authors (Alibaba Group). This is not the official repository:

- Code and documentation: https://github.com/ymxbj/TOPOS
- Paper: https://arxiv.org/abs/2605.14594

## Files

- `TOPOS-VAE.model.pth`
- `TOPOS-DiT/part_*`: `TOPOS-DiT.model.pth`, split because GitHub allows at most 100 MB per file.

```bash
git clone --depth 1 https://github.com/hotfusion/TOPOS.git topos-models && cd topos-models
cat TOPOS-DiT/part_* > TOPOS-DiT.model.pth
sha256sum -c SHA256SUMS
```

Put `TOPOS-VAE.model.pth` and `TOPOS-DiT.model.pth` in `TOPOS/pretrained_ckpt/`.

## Licence

MIT, copyright (c) 2026 HUJING Digital Media & Entertainment Group. See [LICENSE](LICENSE), copied from the official repository; it covers the released checkpoints.
