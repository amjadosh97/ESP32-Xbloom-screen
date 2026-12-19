# Background remover for recipe photos

`u2netp.onnx` is U2-Net (small version) by Xuebin Qin et al., Apache License 2.0
(https://github.com/xuebinqin/U-2-Net), in the ONNX export used by rembg (MIT).
The screen's phone page downloads it once and runs it in the phone's browser with
ONNX Runtime Web (MIT) to cut the bean bag out of a photo. Nothing is uploaded.

ort/ = ONNX Runtime Web 1.18.0 (MIT, Microsoft), single-thread build used by the recipes page.
