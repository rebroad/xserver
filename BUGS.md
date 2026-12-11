# Observed Bugs

## Virtual XR output deletion can destroy a borrowed hardware CRTC

**Location:** `hw/xfree86/drivers/video/modesetting/drmmode_xr_virtual.c`

`drmmode_xr_create_virtual_crtc()` first calls `drmmode_xr_find_unused_hw_crtc()`. When an unused hardware CRTC exists, it returns that existing CRTC instead of allocating a virtual one. Only when no hardware CRTC is available does it create a new virtual CRTC.

`drmmode_xr_delete_virtual_output()` does not distinguish these ownership cases. For every non-NULL `vout->crtc`, it disables the CRTC, destroys its RandR CRTC, and calls `xf86CrtcDestroy()`.

Consequently, deleting an XR output that borrowed an existing hardware CRTC can destroy a CRTC owned by the modesetting driver, disrupting or invalidating the real display configuration. CRTC ownership must be tracked so deletion only destroys resources created specifically for that virtual output.
