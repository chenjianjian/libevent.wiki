# 1.android编译命令+自定义openssl示例：
export PKG_CONFIG_PATH=/home/share/chen/gmssl-for-android/gmssl/lib/pkgconfig/
/home/share/chen/cmake-3.12.0-Linux-x86_64/bin/cmake -DCMAKE_INSTALL_PREFIX=/home/share/chen/gmssl-for-android/libevent-lib -DCMAKE_TOOLCHAIN_FILE=/home/share/chen/android-ndk-r16b/build/cmake/android.toolchain.cmake -DANDROID_ABI=armeabi -DANDROID_PLATFORM=android-14 ../ -DCMAKE_FIND_ROOT_PATH_MODE_LIBRARY=BOTH -DCMAKE_FIND_ROOT_PATH_MODE_PACKAGE=BOTH -DCMAKE_FIND_ROOT_PATH_MODE_INCLUDE=BOTH
make
make install
其中要设置-DCMAKE_FIND_ROOT_PATH_MODE_LIBRARY=BOTH -DCMAKE_FIND_ROOT_PATH_MODE_PACKAGE=BOTH -DCMAKE_FIND_ROOT_PATH_MODE_INCLUDE=BOTH

# 2.编译libevent+openssl静态库
cmake .. -DCMAKE_INSTALL_PREFIX=/home/share/libevent_static -DEVENT__LIBRARY_TYPE=STATIC
make install
/home/share/gmssl_static/lib/libcrypto.a(dso_dlfcn.o): In function `dlfcn_globallookup':
dso_dlfcn.c:(.text+0x11): undefined reference to `dlopen'
dso_dlfcn.c:(.text+0x24): undefined reference to `dlsym'
dso_dlfcn.c:(.text+0x2f): undefined reference to `dlclose'
该问题主要是https-client和regess程序未添加链接-ld -lpthread，-lssl -lcrypto要写在-ldl -lpthread前面

# 3.find_package采用两种模式搜索库：
Module模式：搜索CMAKE_MODULE_PATH指定路径下的FindXXX.cmake文件，执行该文件从而找到XXX库。其中，具体查找库并给XXX_INCLUDE_DIRS和XXX_LIBRARIES两个变量赋值的操作由FindXXX.cmake模块完成（先搜索当前项目里面的Module文件夹里面提供的FindXXX.cmake，然后再搜索系统路径/usr/local/share/cmake-x.y/Modules/FindXXX.cmake）
Config模式：搜索XXX_DIR指定路径下的XXXConfig.cmake文件，执行该文件从而找到XXX库。其中具体查找库并给XXX_INCLUDE_DIRS和XXX_LIBRARIES两个变量赋值的操作由XXXConfig.cmake模块完成。
对于可能没有***.cmake和***Config.cmake的库文件，可以直接找到其头文件和库文件所在文件夹，直接进行路径赋值：
**SET(LAPACK_DIR /usr/local/lib/) SET(LAPACK_INCLUDE_DIR /usr/local/include) SET(LAPACK_LIBRARIES /usr/local/lib)**

# android编译示例：
/home/share/chen/cmake-3.12.0-Linux-x86_64/bin/cmake -DCMAKE_INSTALL_PREFIX=/home/share/chen/gmssl-for-android/libevent-ssl-lib -DCMAKE_TOOLCHAIN_FILE=/home/share/chen/android-ndk-r16b/build/cmake/android.toolchain.cmake -DANDROID_ABI=armeabi -DANDROID_PLATFORM=android-14 -DOpenSSL_ROOT=/home/share/chen/gmssl-for-android/openssl/lib -DOPENSSL_INCLUDE_DIR=/home/share/chen/gmssl-for-android/openssl/include -DOPENSSL_CRYPTO_LIBRARY=/home/share/chen/gmssl-for-android/openssl/lib/libcrypto.a -DOPENSSL_SSL_LIBRARY=/home/share/chen/gmssl-for-android/openssl/lib/libssl.a -DEVENT__LIBRARY_TYPE=STATIC ..

# ios编译示例：
cmake  -DCMAKE_TOOLCHAIN_FILE=../ios.toolchain.cmake -DPLATFORM=SIMULATOR64 -DENABLE_BITCODE=FALSE -DCMAKE_INSTALL_PREFIX=libs/simulator64_x86_64 \
-DEVENT__DISABLE_REGRESS=ON -DEVENT__LIBRARY_TYPE=STATIC -DOpenSSL_ROOT=/Users/est/rutpbuild/ios-mac-borringssl/libs/simulator64_x86_64 \
-DOPENSSL_INCLUDE_DIR=/Users/est/rutpbuild/ios-mac-borringssl/libs/include -DOPENSSL_LIBRARIES=ssl crypto ..

# windows编译
E:\libevent-2.1.12\libevent-2.1.12-stable\build64>cmake ../   -G "Visual Studio 15 2017 Win64" -DCMAKE_INSTALL_PREFIX=./install -DEVENT__LIBRARY_TYPE=STATIC
E:\libevent-2.1.12\libevent-2.1.12-stable\build64>"C:\Program Files (x86)\Microsoft Visual Studio\2017\Enterprise\Common7\IDE\devenv" libevent.sln /build "Release" /project INSTALL.vcxproj