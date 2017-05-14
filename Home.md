Linux Opencv 3.1 설치

1. 패키지 목록을 받아오고

$ sudo apt-get update 
 

2. 컴파일시 필요한 패키지들 설치

$ sudo apt-get install build-essential checkinstall cmake git pkg-config yasm libtiff5-dev libjpeg-dev libjasper-dev libavcodec-dev libavformat-dev libswscale-dev libdc1394-22-dev libxine2-dev libgstreamer0.10-dev libgstreamer-plugins-base0.10-dev  libv4l-dev python-dev python-numpy libtbb-dev libgtk2.0-dev libfaac-dev libmp3lame-dev libopencore-amrnb-dev libopencore-amrwb-dev libtheora-dev libvorbis-dev libxvidcore-dev x264 v4l-utils libopenexr-dev python-tk  libeigen3-dev libx264-dev


$ sudo add-apt-repository ppa:mc3man/gstffmpeg-keep
$ sudo apt-get update
$ sudo apt-get install ffmpeg gstreamer0.10-ffmpeg


3. OpenCV 소스코드 다운로드

$ mkdir opencv_source
$ cd opencv_source
$ git clone https://github.com/opencv/opencv.git
$ git clone https://github.com/opencv/opencv_contrib.git
 
 
4. OpenCV 설정

$ cd opencv
$ mkdir build
$ cd build
$ cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr \
-D BUILD_NEW_PYTHON_SUPPORT=ON -D WITH_V4L=ON \
-D WITH_TBB=ON -D WITH_IPP=OFF \
-DOPENCV_EXTRA_MODULES_PATH=../../opencv_contrib/modules  ../ 


5. OpenCV 컴파일 후 설치

$ make  -j $(nproc)
$ sudo make install
$ sudo ldconfig


6. opencv  버전 확인 및 예제 컴파일

$ pkg-config --modversion opencv
3.1.0


아래 소스코드를 main.cpp라는 이름으로 작성

#include "opencv2/opencv.hpp"  
#include <iostream>  
  
using namespace cv;  
using namespace std;  
  
  
  
int main(int, char**)  
{  
    //웹캡으로 부터 데이터 읽어오기 위해 준비  
    VideoCapture cap1(0);  
    if (!cap1.isOpened())  
    {  
        printf("첫번째 카메라를 열수 없습니다. \n");  
    }  
  
  
    Mat frame1;  
    namedWindow("camera1", 1);  
   
  
    for (;;)  
    {  
  
        //웹캡으로부터 한 프레임을 읽어옴  
        cap1 >> frame1;  
  
        imshow("camera1", frame1);  
  
        //  
        if (waitKey(20) >= 0) break;  
    }  
  
  
    return 0;  
}  
 
Colored by Color Scripter
cs



컴파일 후.. 실행시켜봄..
g++ -o main main.cpp `pkg-config opencv --cflags --libs`
./main


opencv 2.4가 설치되어 제대로 동작되지 않는 경우 이전 버전 제거가 필요합니다.
$ pkg-config --modversion opencv
2.4.9.1

$ sudo apt-get autoremove opencv-doc opencv-data libopencv-dev libopencv2.4-java libopencv2.4-jni python-opencv libopencv-core2.4 libopencv-gpu2.4 libopencv-ts2.4 libopencv-photo2.4 libopencv-contrib2.4 libopencv-imgproc2.4 libopencv-superres2.4 libopencv-stitching2.4 libopencv-ocl2.4 libopencv-legacy2.4 libopencv-ml2.4 libopencv-video2.4 libopencv-videostab2.4 libopencv-objdetect2.4 libopencv-calib3d2.4


제거하고 나면 다시 정상동작됩니다.
$ pkg-config --modversion opencv
3.1.0

혹 컴파일이 안되고 헤더파일이 없다는 에러가 난다면, 2.4대 버전 opencv가 삭제되면서 헤더파일이 같이 지워진 경우입니다. opencv를 빌드한 위치(make 명령을 실행한 위치)로 이동하여 make sudo install을 해주면 해결됩니다.