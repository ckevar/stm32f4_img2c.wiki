# IMAGE ON THE LCD35RT, USING STM32F4-Discovery 
#### This is not a tutorial HowTo display an image on the LCD using the STM32F4, this is an unofficial documentation how the image is presented to be displayed.

There are several softwares developed by ST or third party to dump the binaries of an BMP file and generate c code and header files. However, I did not find any software available for linux,  so, after reading how the BMP files is organized and what type of images uses this LCD controller. I wrote a [code](https://github.com/ckevar/stm32f4_img2c) to generate C and header files. 