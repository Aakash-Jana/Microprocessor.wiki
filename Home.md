Welcome to the Microprocessor wiki!
This microprocessor has all the files and signals required for the complete analysis of the microprocessor working.
It also includes Prof.Salt's testbench for testing students in different exams. 
The intention with this project is to serve as an idea and a working sample of the microprocessor to aid in the understanding
of the development of this micro. 
It involves 2 Intel IP blocks ROM 1-PORT (program_memory.v)
and RAM 1-PORT (data_mamory.v) . The other 3 system verilog modules 1) program sequencer 2) Instruction decoder 3) computation unit were developed 
over the course of the learning process. 
If you are a typical computer nerd, that loves to geek out on x86 or ARM computers and PC parts you can think of yourself as building a PC only in this 
case your code creates the hardware on an FPGA. 
The Program sequencer is almost like a bootloader but ofcourse its very different but the analogy helps me a bit. 
The program memory , think of it as an SSD or HDD in modern PCs.
The Instruction decoder , think of it as a translator which understands the binary code and triggers things in the program sequencer and computational unit.
The analogy i like is, imagine the microprocessor is a puppet show, the instruction decoder is the part the pupeteer holds and moves, 
the strings attached to the remote move the arms and legs of the puppet, the puppet is the computational unit.
nothing actually happens in the ID but it makes the other parts do things it wants.
Last but not the least the data memory is RAM. but guess what thats not the end.
The little registers inside the micro are like cache memory. 
Our micro really is a good example of the Load-Store architecture. 

It is is an amazing project and if you find time try to do implement this micro in Cadence Virtuoso and create your design files. 
Trust me there is nothing more full of pride than saying you designed a micro processor which can be taped out !