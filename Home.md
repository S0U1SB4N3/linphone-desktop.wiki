Welcome to the linphone-desktop wiki!

this is primarily tested on a macOS High Sierra OS 10.13.1 


the source was gathered from 

================================================================================================

git clone https://github.com/BelledonneCommunications/linphone-desktop.git --recursive

on Dec 14, 2017 at 1600 or 4:00pm cst

================================================================================================

USE THIS SOURCE BELOW FOR THIS PROJECT 
======================================
git clone https://github.com/BelledonneCommunications/linphone-desktop.git --recursive

the following commands were ran for the first time build 

sudo ./prepare.py -c 

sudo ./prepare.py -p desktop -DENABLE_NON_FREE_CODECS=ON -DENABLE_GPL_THIRD_PARTIES=NO -DENABLE_FFMPEG=NO 


open WORK/desktop/PACKAGE/Linphone.app


----------------------------------------------------------------------------------------

you will need to install java and qt creator free prior to running make commands above 

you will also need to add the following paths by copy pasting this into your terminal in the 

same directory that the linphone-desktop folder is in 

export PATH=/usr/local/bin:$PATH
Qt5_DIR="/usr/local/Cellar/qt/5.9.1/mkspecs/features/data/cmake"
PATH="/usr/local/Cellar/qt/5.9.1/bin/:$PATH"