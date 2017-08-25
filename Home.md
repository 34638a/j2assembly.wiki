Welcome to the j2assembly wiki!

I will document when I get time. The easiest way to read through the code until then is to start at BasicTestCode.Java and follow through from there. If you understand java you should be able to get the gist of it :)

# Compiling
I am sorry to inform you all that I use windows. So here is the code to compile on windows.
Please first navigate to the directory of your code to compile and run the following command.
Key parts of interest are in bold
C:/WinAVR-20100110/bin/avr-gcc **test.c** -mmcu=**atmega328p** -Os -DF_CPU=**16000000UL** -std=gnu99 -o testCompiled.out;
C:/WinAVR-20100110/bin/avr-objcopy -O ihex testCompiled.out compile.hex;
"C:/Program Files (x86)/Arduino/hardware/tools/avr/bin/avrdude" -C"C:/Program Files (x86)/Arduino/hardware/tools/avr/etc/avrdude.conf" -v -patmega328p -carduino -PCOM7 -b115200 -Uflash:w:./compile.hex:i

