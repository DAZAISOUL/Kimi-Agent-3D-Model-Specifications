# Kimi Agent — 3D Model Specifications

This repository stores the source package and reference assets for the Kimi Agent 3D character model.

## Source archive

- Original filename: `Kimi_Agent_3D模型制作规范.zip`
- Original size: **108,416,563 bytes (103.4 MiB)**
- Contents: 9 files, including the GLB models, A-pose reference, preview/check images, and the views ZIP.
- The archive was split into five binary parts to make each part easier to transfer. The original bytes are preserved; no model was re-exported or reduced in quality.

## Reassemble the archive

Download all five files from the release/attachments supplied with this project, place them in the same folder, then run:

**Windows (Command Prompt):**
```bat
copy /b Kimi_Agent_3D_Model_Specifications.zip.part01+Kimi_Agent_3D_Model_Specifications.zip.part02+Kimi_Agent_3D_Model_Specifications.zip.part03+Kimi_Agent_3D_Model_Specifications.zip.part04+Kimi_Agent_3D_Model_Specifications.zip.part05 Kimi_Agent_3D_Model_Specifications.zip
```

**macOS / Linux:**
```sh
cat Kimi_Agent_3D_Model_Specifications.zip.part01 Kimi_Agent_3D_Model_Specifications.zip.part02 Kimi_Agent_3D_Model_Specifications.zip.part03 Kimi_Agent_3D_Model_Specifications.zip.part04 Kimi_Agent_3D_Model_Specifications.zip.part05 > Kimi_Agent_3D_Model_Specifications.zip
```

After reassembly, verify the ZIP opens normally before extracting it. The SHA-256 checksums for every part are recorded in `PARTS-SHA256.txt`.

## Package contents

- `apose_reference.png`
- `character_apose.glb`
- `character_apose.preview.png`
- `character_apose_160cm.glb`
- `character_apose_check_34.png`
- `character_apose_check_back.png`
- `character_apose_check_front.png`
- `character_apose_check_side.png`
- `character_apose_check_views.zip`

## Binary hosting note

The repository documentation and checksum manifest are committed here. The connected GitHub integration does not expose a binary upload or Git LFS transfer action, so the five binary parts are prepared separately and are **not yet stored in this repository**. Do not treat the part download links in the chat as GitHub-hosted assets.
