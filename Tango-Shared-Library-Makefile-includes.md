`include $(CLEAR_VARS)`
`LOCAL_MODULE:= cutils`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libcutils.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= utils`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libutils.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= log`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/liblog.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= binder`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libbinder.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= nativeloader`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libnativeloader.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= android_runtime`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libandroid_runtime.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= wilhelm`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libwilhelm.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= c++`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libc++.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= m`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libm.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= backtrace`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libbacktrace.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= nativehelper`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libnativehelper.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= memtrack`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libmemtrack.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= androidfw`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libandroidfw.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= expat`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libexpat.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= netutils`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libnetutils.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= ui`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libui.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= gui`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libgui.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= input`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libinput.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= inputflinger`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libinputflinger.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= camera_client`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libcamera_client.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= camera_metadata`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libcamera_metadata.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= skia`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libskia.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= sqlite`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libsqlite.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= EGL`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libEGL.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= GLESv1_CM`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libGLESv1_CM.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= GLESv2`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libGLESv2.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= vulkan`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libvulkan.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= ETC1`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libETC1.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= hardware`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libhardware.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= hardware_legacy`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libhardware_legacy.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= selinux`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libselinux.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= sonivox`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libsonivox.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= crypto`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libcrypto.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= ssl`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libssl.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= icuuc`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libicuuc.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= icui18n`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libicui18n.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= media`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libmedia.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= jpeg`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libjpeg.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= usbhost`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libusbhost.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= harfbuzz_ng`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libharfbuzz_ng.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= z`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libz.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= audioutils`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libaudioutils.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= pdfium`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libpdfium.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= img_utils`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libimg_utils.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= netd_client`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libnetd_client.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= radio`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libradio.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= soundtrigger`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libsoundtrigger.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= minikin`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libminikin.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= processgroup`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libprocessgroup.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= nativebridge`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libnativebridge.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= radio_metadata`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libradio_metadata.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= memunreachable`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libmemunreachable.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= hwui`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libhwui.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= regionalization`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libregionalization.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= stagefright`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libstagefright.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= stagefright_foundation`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libstagefright_foundation.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= effects`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libeffects.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= stagefright_http_support`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libstagefright_http_support.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= base`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libbase.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= unwind`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libunwind.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= stdc++`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libstdc++.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= sync`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libsync.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= png`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libpng.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= ft2`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libft2.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= dng_sdk`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libdng_sdk.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= piex`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libpiex.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= wpa_client`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libwpa_client.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= pcre`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libpcre.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= packagelistparser`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libpackagelistparser.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= nbaio`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libnbaio.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= speexresampler`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libspeexresampler.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= protobuf-cpp-lite`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libprotobuf-cpp-lite.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= RS`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libRS.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= RScpp`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libRScpp.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= drmframework`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libdrmframework.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= mediautils`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libmediautils.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= opus`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libopus.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= stagefright_omx`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libstagefright_omx.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= stagefright_yuv`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libstagefright_yuv.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= vorbisidec`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libvorbisidec.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= powermanager`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libpowermanager.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= stagefright_enc_common`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libstagefright_enc_common.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= stagefright_avc_common`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libstagefright_avc_common.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= lzma`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/liblzma.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= binary_parse`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libbinary_parse.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= image_type_recognition`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libimage_type_recognition.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= tiff_directory`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libtiff_directory.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= RS_internal`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libRS_internal.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= bcinfo`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libbcinfo.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= LLVM`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libLLVM.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= avenhancements`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libavenhancements.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= stagefright_httplive`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libstagefright_httplive.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= mediaplayerservice`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libmediaplayerservice.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= stagefright_wfd`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libstagefright_wfd.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= ExtendedExtractor`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libExtendedExtractor.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= dashplayer`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libdashplayer.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= art`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libart.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= sigchain`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libsigchain.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= lz4`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/liblz4.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= android`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libandroid.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= camera2ndk`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libcamera2ndk.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= GLESv3`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libGLESv3.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= jnigraphics`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libjnigraphics.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= mediandk`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libmediandk.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= mediadrm`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libmediadrm.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= OpenMAXAL`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libOpenMAXAL.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= OpenSLES`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libOpenSLES.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= webviewchromium_plat_support`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libwebviewchromium_plat_support.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= OpenCL`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libOpenCL.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= gsl`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libgsl.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= CB`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libCB.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= qti_performance`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libqti_performance.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= qti-perfd-client`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libqti-perfd-client.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= tango_hal`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libtango_hal.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= LiftParser`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libLiftParser.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= adsprpc`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libadsprpc.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= tango_hardware`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libtango_hardware.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= tango_surface_texture`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libtango_surface_texture.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= -ims-rcscmjni`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/lib-ims-rcscmjni.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= -imsrcscmclient`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/lib-imsrcscmclient.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= -imsrcscm`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/lib-imsrcscm.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= -imsdpl`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/lib-imsdpl.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= -imsqimf`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/lib-imsqimf.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= diag`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libdiag.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= qmiservices`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libqmiservices.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= dsi_netctrl`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libdsi_netctrl.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= time_genoff`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libtime_genoff.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= -imsxml`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/lib-imsxml.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= idl`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libidl.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= qmi`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libqmi.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= qdi`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libqdi.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= netmgr`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libnetmgr.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= dsutils`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libdsutils.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= configdb`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libconfigdb.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= qmi_cci`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libqmi_cci.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= qmi_common_so`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libqmi_common_so.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= qmi_client_qmux`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libqmi_client_qmux.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= qmi_client_helper`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libqmi_client_helper.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= mdmdetect`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libmdmdetect.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= xml`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libxml.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= qmi_encdec`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libqmi_encdec.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= smemlog`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libsmemlog.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= -imsrcscmservice`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/lib-imsrcscmservice.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= cxsparse`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libcxsparse.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= art-compiler`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libart-compiler.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= vixl`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libvixl.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= javacore`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libjavacore.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= openjdk`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libopenjdk.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= openjdkjvm`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libopenjdkjvm.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= track.msm8996`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/memtrack.msm8996.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= qti-at`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libqti-at.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= qti-gt`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libqti-gt.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= xml2`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libxml2.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= media_jni`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libmedia_jni.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= mtp`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libmtp.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= exif`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libexif.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= stagefright_amrnb_common`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libstagefright_amrnb_common.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= extmedia_jni`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libextmedia_jni.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= javacrypto`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libjavacrypto.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= keystore-engine`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libkeystore-engine.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= keystore_binder`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libkeystore_binder.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= keymaster_messages`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libkeymaster_messages.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= softkeymasterdevice`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libsoftkeymasterdevice.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= keymaster1`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libkeymaster1.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= EGL_adreno`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libEGL_adreno.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= adreno_utils`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libadreno_utils.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= GLESv2_adreno`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libGLESv2_adreno.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= llvm-glnext`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libllvm-glnext.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= GLESv1_CM_adreno`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libGLESv1_CM_adreno.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= SubDriverAndroid`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/eglSubDriverAndroid.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= lloc.msm8996`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/gralloc.msm8996.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= memalloc`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libmemalloc.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= qdMetaData`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libqdMetaData.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= qdutils`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libqdutils.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= qservice`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libqservice.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= compiler_rt`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libcompiler_rt.so`
`include $(PREBUILT_SHARED_LIBRARY)`

`include $(CLEAR_VARS)`
`LOCAL_MODULE:= webviewchromium_loader`
`LOCAL_SRC_FILES:= ../jni/lib/$(TARGET_ARCH_ABI)/libwebviewchromium_loader.so`
`include $(PREBUILT_SHARED_LIBRARY)`