```python
import vapoursynth as vs
import mvsfunc as mvf
import muvsfunc as muf
import functools

core=vs.get_core()
core.max_cache_size=5000

src=r"%File1%"
opt=r"%File2%"
fmt="yuv420p16"

source=lambda path:core.lsmas.LibavSMASHSource(path,format=fmt)if path.lower().endswith("mp4")else core.lsmas.LWLibavSource(path,format=fmt)

src=mvf.GetPlane(source(src))
opt=mvf.GetPlane(source(opt))

if src.width!=opt.width:src=src.resize.Bicubic(width=opt.width,height=opt.height,format=vs.GRAY16)

def callback(n,f,clip):
  print(n,(1-min(1,float(f.props.PlaneGMSD)))*100,flush=True)
  #clip=core.text.Text(clip,str(n)+" "+str(f.props.PlaneGMSD))
  return clip

cmp=muf.GMSD(opt,src)
cmp=core.std.FrameEval(cmp,functools.partial(callback,clip=cmp),prop_src=[cmp])
cmp.set_output()
```