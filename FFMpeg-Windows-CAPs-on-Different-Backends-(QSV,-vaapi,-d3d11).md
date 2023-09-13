# Decoder
  | QSV | vaapi | d3d11
-- | -- | -- | --
avc 8bit 420 | √ | √ | √
hevc 8bit 420 | √ | √ | √
hevc 8bit 422 | √ | × | ×
hevc 8bit 444 | √ | × | ×
hevc 10bit 420 | √ | √ | √
hevc 10bit 422 | √ | × | ×
hevc 10bit 444 | √ | × | ×
hevc 12bit 420 | √ | × | ×
hevc 12bit 422 | √ | × | ×
hevc 12bit 444 | √ | × | ×
vp9 8bit 420 | √ | √ | √
vp9 8bit 444 | √ | × | ×
vp9 10bit 420 | √ | √ | √
vp9 10bit 444 | √ | × | ×
vp9 12bit 420 | √ | × | ×
vp9 12bit 444 | √ | × | ×
av1 8bit 420 | √ | √ | √
av1 10bit 420 | √ | √ | √
mpeg2 8bit 420 | √ | × | √
jpeg 8bit 420 | √ | × | ×
vc1 8bit 420 | √ | × | √


# Encoder

  | QSV | vaapi | d3d11
-- | -- | -- | --
avc 8bit 420 | √ | √ | ×
hevc 8bit 420 | √ | √ | ×
hevc 8bit 422 | √ | × | ×
hevc 8bit 444 | √ | × | ×
hevc 10bit 420 | √ | √ | ×
hevc 10bit 422 | √ | × | ×
hevc 10bit 444 | √ | × | ×
hevc 12bit 420 | √ | × | ×
hevc 12bit 422 | √ | × | ×
hevc 12bit 444 | √ | × | ×
vp9 8bit 420 | √ | × | ×
vp9 8bit 444 | √ | × | ×
vp9 10bit 420 | √ | × | ×
vp9 10bit 444 | √ | × | ×
vp9 12bit 420 | √ | × | ×
vp9 12bit 444 | √ | × | ×
av1 8bit 420 | √(DG2) | × | ×
av1 10bit 420 | √(DG2) | × | ×
mpeg2 8bit 420 | √ | × | ×
jpeg 8bit 420 | √ | × | ×
vc1 8bit 420 | √ | × | ×


# VPP

  | QSV | vaapi | d3d11
-- | -- | -- | --
brightness | √ | × | ×
composite | √ | × | ×
contrast | √ | × | ×
csc | √ | × | ×
deinterlace | √ | × | ×
denoise | √ | × | ×
hue | √ | × | ×
mirroring | √ | √ | ×
rotation | √ | √ | ×
saturation | √ | × | ×
scale | √ | × | ×
sharpen | √ | × | ×
stack | √ | × | ×
transpose | √ | × | ×