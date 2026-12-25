Quaternius · Universal Animation Library — CC0 1.0 motion set, re-exported as VRMA 1.0
=====================================================================================
Creator: Quaternius (https://quaternius.itch.io/universal-animation-library)
License: CC0 1.0 Universal (public domain dedication)
  https://creativecommons.org/publicdomain/zero/1.0/
VRMA conversion / verified CC0 pack: 3D Retarget Online (VRMA Viewer)
  https://3dretarget.com/zh/vrma-viewer

Bundled files (all are VRMC_vrm_animation 1.0, 30 fps LINEAR keyframes):
  idle.vrma          <- https://3dretarget.com/market/motions/quaternius-idle/quaternius-idle.vrma
  idle-talking.vrma  <- https://3dretarget.com/market/motions/quaternius-idle-talking/quaternius-idle-talking.vrma
  walk.vrma          <- https://3dretarget.com/market/motions/quaternius-walk/quaternius-walk.vrma
  jog.vrma           <- https://3dretarget.com/market/motions/quaternius-jog/quaternius-jog.vrma
  sprint.vrma        <- https://3dretarget.com/market/motions/quaternius-sprint/quaternius-sprint.vrma
  jump-land.vrma     <- https://3dretarget.com/market/motions/quaternius-jump-land/quaternius-jump-land.vrma
  walk-formal.vrma   <- https://3dretarget.com/market/motions/quaternius-walk-formal/quaternius-walk-formal.vrma

SHA-256:
  idle-talking.vrma  d3fa9c2f467c869a299b0d85d234b297ee643d00198de5db7284fa4e3d4ceec0
  idle.vrma          6a5c20c0ab927a7f87c923b82113fb677cf9315f5b0cbe3d1de4586ae4a0a925
  jog.vrma           cdff179d6a57b3264e590c3ce4a253dd16938922f31c07eb16f5d32a544afb9b
  jump-land.vrma     eaa671368fce3ea5593c8efd4a0ebfcbc23e2dc6aa0cfc8a96377087a8675bd2
  sprint.vrma        bfb6ba85fa4c40f0e2207850f16c4eb33d44092f6f63371660d31be3e3f0d750
  walk-formal.vrma   683da08df08ad96255ea84a30e89bb696beaf4dbdd614f706a46da62656b1d95
  walk.vrma          10a548a733b5a7e1d2d88c7c7f789b8baf0f71ed6b45ef3e53ee2957cc0d20a3

Runtime notes:
  * The clips address humanoid roles, so they are retargeted to Sendagaya Shino
    at load time by @pixiv/three-vrm-animation.
  * Locomotion clips keep their authored hip bob/sway; their linear forward root
    travel is removed in src/character/animations.js and the world movement is
    driven by Player physics so the girl never slides away from the camera.
  * "idle-talking" plays only as a short expression accent after interactions.
    "jump-land" is played when touching down. The airborne phase is a layered
    pose override on top of the locomotion clip, because the CC0 viewer pack
    does not include a full airborne jump clip.
