# Manuel Derleme

OpenCV görüntü işleme kütüphanesi aşağıdaki bayrak dizisiyle derlenmelidir. (Derleme işlemi klasik derleme ile aynı şekildedir.) Ayrıca sistemde Eigen ve TBB kütüphanelerinin bulunması gerekmektedir.

>     -D BUILD_opencv_apps=OFF \
>     -D BUILD_DOCS=OFF \
>     -D BUILD_EXAMPLES=OFF \
>     -D BUILD_opencv_python2=OFF \
>     -D BUILD_opencv_python3=OFF \
>     -D BUILD_PERF_TESTS=OFF \
>     -D BUILD_TESTS=OFF \
>     -D CMAKE_BUILD_TYPE=RELEASE \
>     -D CMAKE_INSTALL_PREFIX=/usr/local \
>     -D CUDA_FAST_MATH=OFF \
>     -D ENABLE_FAST_MATH=ON \
>     -D INSTALL_C_EXAMPLES=OFF \
>     -D INSTALL_PYTHON_EXAMPLES=OFF \
>     -D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib/modules \
>     -D OPENCV_ENABLE_NONFREE=OFF \
>     -D PYTHON_DEFAULT_EXECUTABLE=$(which python3) \
>     -D WITH_CUBLAS=OFF \
>     -D WITH_CUDA=OFF \
>     -D WITH_EIGEN=ON \
>     -D WITH_GPHOTO2=OFF \
>     -D WITH_GSTREAMER=OFF \
>     -D WITH_GTK=ON \
>     -D WITH_GTK_2_X=ON \
>     -D WITH_IPP=ON \
>     -D WITH_NVCUVID=OFF \
>     -D WITH_OPENCL=OFF \
>     -D WITH_OPENEXR=OFF \
>     -D WITH_OPENGL=OFF \
>     -D WITH_TBB=ON ..

# Otomatik Derleme

Otomatik derleme ve kurulum için (OpenCV 3.3.0) [linkteki](http://ilkeraksoy.net/wp-content/uploads/2017/09/opencv_install.sh) bash script’inin çalıştırılması yeterlidir. (Script Linux-Ubuntu dağıtımı baz alınarak hazırlanmıştır.)

