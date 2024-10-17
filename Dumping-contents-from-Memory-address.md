Contents in a memory address can be dumped in windbg using dd,db,da,dp,dc commands

Let's do this with the below program that allocates memory for integer and character pointer, write it to the memory and finally free the memory.


`#include <stdio.h>`
`#include <stdlib.h>`

`int main()`
`{`
	`printf("Welcome to Memory Demo\n");`
	`int* imem;`
	`char* cmem;`
	`void* vmem;`
	`imem = malloc(sizeof(int) * 10);`
	`int i = 0;`
	`for (i = 0; i < 10; i++)`
	`{`
		`imem[i] = i+1;`
		`printf("%d\n", imem[i]);`
		`printf("%p\n", imem);`
	`}`
	`for (i = 0; i < 10; i++)`
	`{`
		`printf("%d\n", imem[i]);`
	`}`
	`cmem = (char*)malloc(sizeof(char) * 10);		`
	`for (i = 0; i < 10; i++)`
	`{`
		`cmem[i] = 's';`
	`}	`
	`i = 0;`
	`for (i = 0; i < 10; i++)`
	`{`
		`printf("%c", *(cmem + i));`
	`}`
	`free(imem);`
	`free(cmem);`
`}`

Opening this on Windbg to obtain the memory address

0:000> dv
imem = 0x0000017e`ec90bde0

Looking at the address this can be judged as Heap memory and not a stack memory

The processor supports the following data sizes −

	• Word: a 2-byte data item
	• Doubleword: a 4-byte (32 bit) data item
	• Quadword: an 8-byte (64 bit) data item
	• Paragraph: a 16-byte (128 bit) area
	• Kilobyte: 1024 bytes
        * Megabyte: 1,048,576 bytes

dd - dumps in 4 bytes alignment
da - dumps in ascii 
dq/dp - dumps in 8 bytes alignment
dps - dumps in 8-byte pointer size alignmnet
db - dumps in bytes 


dd by default shows 128 bytes of memory , our address is pointing to integer which is 4 bytes so we used dd

`0:000> dd 0000017e`ec90bde0`
`0000017e`ec90bde0  **00000001 **00000002 00000003 00000004    ------> each block here is 4 byte and this alone line shows 16 bytes in little endian format`
`0000017e`ec90bdf0  00000005 00000006 00000007 00000008`
`0000017e`ec90be00  00000009 **0000000a** fdfdfdfd abababab`
`0000017e`ec90be10  abababab abababab abababab feeefeee`
`0000017e`ec90be20  00000000 00000000 00000000 00000000`
`0000017e`ec90be30  feeefeee feeefeee 833559c0 0000cb59`
`0000017e`ec90be40  ec90f880 0000017e ec90f630 0000017e`
`0000017e`ec90be50  feeefeee feeefeee feeefeee feeefeee`

If you want to see at byte level use db

0:000> db 0000017e`ec90bde0 
0000017e`ec90bde0  01 00 00 00 02 00 00 00-03 00 00 00 04 00 00 00  ................ --------> each block here is 1 byte
0000017e`ec90bdf0  05 00 00 00 06 00 00 00-07 00 00 00 08 00 00 00  ................
0000017e`ec90be00  09 00 00 00 0a 00 00 00-fd fd fd fd ab ab ab ab  ................
0000017e`ec90be10  ab ab ab ab ab ab ab ab-ab ab ab ab ee fe ee fe  ................
0000017e`ec90be20  00 00 00 00 00 00 00 00-00 00 00 00 00 00 00 00  ................
0000017e`ec90be30  ee fe ee fe ee fe ee fe-c0 59 35 83 59 cb 00 00  .........Y5.Y...
0000017e`ec90be40  80 f8 90 ec 7e 01 00 00-30 f6 90 ec 7e 01 00 00  ....~...0...~...
0000017e`ec90be50  ee fe ee fe ee fe ee fe-ee fe ee fe ee fe ee fe  ................

If you need to display only 1 byte at a time

0:000> db 0000017e`ec90bde0 L1
0000017e`ec90bde0  01 

add 4 to get the next value in address, 

0:000> db 0000017e`ec90bde0+4 L1
0000017e`ec90bde4  02  

similar we can dump cmem as we know it is character use da 

0:000> da 0x0000017e`ec90be70
0000017e`ec90be70  "ssssssssss......................"
0000017e`ec90be90  ""

0:000> da 0x0000017e`ec90be70+1 L1 ---> as the size of char is 1
0000017e`ec90be70  "s"

0:000> da 0x0000017e`ec90be70+2 L1
0000017e`ec90be71  "s"

So, every address is memory is referenced for 1 byte i.e byte-addressable
