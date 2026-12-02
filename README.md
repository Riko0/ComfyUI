# Kandinsky ImageSR 2.0 reference

This example uses the official BF16 transformer and FLUX.1 VAE from
[Kandinsky ImageSR 2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0).

- [Input](imagesr-test-input.png) · 390 × 268
- [ComfyUI output](native-x4-c4.png) · 1560 × 1072
- [Kandinsky Lab reference output](reference-x4-c4.png) · 1560 × 1072
- [ComfyUI API workflow](imagesr-api-workflow.json)

Both runs use ×4, Creativity 4 (flow timestep 0.244), 1024 px output tiles
and 25% overlap. VAE encoding uses the posterior mode. No noise or seed is
used. The native run uses the built-in diffusion and VAE loaders.

The input comes from [Shinjuku Kabukicho Tokyo](https://commons.wikimedia.org/wiki/File:Shinjuku-Kabukicho-Tokyo.jpg)
by Marco Togni, under [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/).
The photo was resized to 393 × 273 and cropped by 3 px on the left and 5 px
on top. The linked outputs are upscaled derivatives of this image.

To run the API workflow place the official transformer and VAE files in
`models/diffusion_models/kandinsky_imagesr_2.0_bf16.safetensors` and
`models/vae/flux1_schnell_vae.safetensors` respectively. Place the input PNG in
ComfyUI's input directory, then send the workflow as the `prompt` field to
the local ComfyUI `/prompt` endpoint.
