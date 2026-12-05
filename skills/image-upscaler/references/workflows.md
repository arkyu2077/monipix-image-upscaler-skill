# Monipix AI Image Upscaler — Specialized Workflows

## 1. Blurry Product Photo & Label Restoration (2x–4x)

Use when the user uploads a compressed marketplace photo, screenshot, or portrait where faces, logos, and packaging typography must remain faithful without AI re-imagining.

1. **Import first**: Call `upload_upscale_image` with the attached image (`source_image`) or HTTPS URL (`source_image_url`). Never skip upload or pass a local filesystem path.
2. **Choose the right scale (all scales cost 1 credit)**:
   - Use `scale: 2` when the source is already ~1000–1500 px wide and needs sharper edges, cleaner typography, or artifact removal for web listings.
   - Use `scale: 4` (default) for soft phone photos, cropped product shots, or social thumbnails targeting crisp 4K detail.
3. **Run & inspect**: Call `upscale_image` and pass `source_image_url` and `scale` to `get_upscale_status` (only when polling in text clients, honoring `pollAfterSeconds` and `nextAction`). Remind the user to drag the Before/After slider over small label text and fine textures to confirm fidelity.

## 2. Print-Ready 8K / 16K Enlargement

Use when preparing posters, wall art, exhibition graphics, or archival scans for large-format print.

1. **Quote if uncertain**: If the user wants to verify balance first, call `quote_upscale` (`scale: 8` or `scale: 16`) without starting a job.
2. **Select scale**:
   - `scale: 8` (up to 8K) for crisp A2/A1 posters and high-DPI editorial spreads.
   - `scale: 16` (up to 16K) for large banners, fine-art canvases, or heavily cropped historical photographs.
3. **Verify final asset**: Share the durable output URL returned in `get_upscale_status` once `nextAction` is `present_output` so the user can inspect full-resolution detail before sending to print.
