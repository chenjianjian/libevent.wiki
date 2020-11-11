1.android编译命令+自定义openssl示例：
export PKG_CONFIG_PATH=/home/share/chen/gmssl-for-android/gmssl/lib/pkgconfig/
/home/share/chen/cmake-3.12.0-Linux-x86_64/bin/cmake -DCMAKE_INSTALL_PREFIX=/home/share/chen/gmssl-for-android/libevent-lib -DCMAKE_TOOLCHAIN_FILE=/home/share/chen/android-ndk-r16b/build/cmake/android.toolchain.cmake -DANDROID_ABI=armeabi -DANDROID_PLATFORM=android-14 ../ -DCMAKE_FIND_ROOT_PATH_MODE_LIBRARY=BOTH -DCMAKE_FIND_ROOT_PATH_MODE_PACKAGE=BOTH -DCMAKE_FIND_ROOT_PATH_MODE_INCLUDE=BOTH
make
make install
其中要设置-DCMAKE_FIND_ROOT_PATH_MODE_LIBRARY=BOTH -DCMAKE_FIND_ROOT_PATH_MODE_PACKAGE=BOTH -DCMAKE_FIND_ROOT_PATH_MODE_INCLUDE=BOTH

2.编译libevent+openssl静态库
cmake .. -DCMAKE_INSTALL_PREFIX=/home/share/libevent_static -DEVENT__LIBRARY_TYPE=STATIC
make install
/home/share/gmssl_static/lib/libcrypto.a(dso_dlfcn.o): In function `dlfcn_globallookup':
dso_dlfcn.c:(.text+0x11): undefined reference to `dlopen'
dso_dlfcn.c:(.text+0x24): undefined reference to `dlsym'
dso_dlfcn.c:(.text+0x2f): undefined reference to `dlclose'
该问题主要是https-client和regess程序未添加链接-ld -lpthread，-lssl -lcrypto要写在-ldl -lpthread前面
