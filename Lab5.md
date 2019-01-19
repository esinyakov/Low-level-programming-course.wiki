Task1
Make a program of two modules. The lr05-1-1.asm module contains a description of the stack, a data segment with the variable X db `R`, and a code segment with an entry point. lr05-1-1.asm control is transferred to lr05-1-2.asm (there should be one code segment in the program), where the output in video memory is the values from X to the 3rd row and the 2nd column and exit from the program by RET. The video memory should represent the DS2 segment of the second module, its beginning is the byte variable CA, the second familiarity in the third line is the variable Z (use the ORG and LABEL directives).

Task2
Make a program of two modules. The modules lr05-2-1.asm and lr05-2-2.asm must have a description of the SD1 memory segment, starting with the same paragraph. In SD1 of the module lr05-2-1.asm, the word W must be declared with an initial value of 3444h, and in SD1 of the module lr05-2-2asm byte variables C1 and C2 must be declared. The code segment should be declared only in the second module. The program should output the values of C1 and C2 in the form of characters.

Task3
Create a single module program lr05-3-1.asm, containing only one code segment and three data segments SD1, SD2, SD3. The data segments must have lengths of 64K-2 and descriptions of byte variables S1, S2, S3 with initial values. These values are displayed in the form of characters sequentially, starting with new lines.

Task4
Make a program of two source modules. Module 1 should contain descriptions of the STK stack segment, the SD1 data segment (with the variable X DB 'X') and the description part of the SC1 code segment. Module 2 must contain a description of the data segment SD2 (with variable Y DB 'Y') and another part of the description of the data segment SC2.
Management should get Module 1 and immediately transfer control to Module 2 using the JMP command.
In Module 2, you should change the values of the variables X and Y, and display the value of the variable Y (that is, the 'Y' character) using the DOS function 2 and exit the program using the INT 21h function 4Ch.

Задание1
Составить программу из двух модулей. Модуль lr05-1-1.asm содержит описание стека, сегмента данных с переменной X db `R`  и сегмент кода с точкой входа. lr05-1-1.asm управление передаётся в lr05-1-2.asm (в программе должен быть один сегмент кода), где выполняется вывод в видеопамять значения из X в 3-ю строку и 2-й столбец и выход из программы по RET. Видеопамять должен представлять сегмент DS2 второго модуля, его начало – байтовая переменная  CA, второе знакоместо в третьей строке – переменная Z (использовать директивы ORG и LABEL).

Задание2
Составить программу из двух модулей. Модули lr05-2-1.asm и lr05-2-2.asm должны иметь описание сегмента памяти SD1, начинающееся с одного и того же параграфа ОП. В SD1 модуля lr05-2-1.asm должно быть объявлено слово W с начальным значением 3444h, а в SD1 модуля lr05-2-2asm должны быть объявлены байтовые переменные C1 и C2. Сегмент кода должен быть объявлен только во втором модуле. Программа должна выводить значения  C1 и C2 в виде символов.

Задание3
Составить одномодульную программу lr05-3-1.asm, содержащую только один сегмент кода и три сегмента данных SD1, SD2, SD3. Сегменты данных должны иметь длины 64К-2 и описания байтовых переменных S1, S2, S3 с начальными значениями. Эти значения вывести в виде символов последовательно, начиная с новых строк.

Задание4
Составить программу из двух исходных модулей. Модуль 1 должен содержать описания сегмента стека STK, сегмента данных SD1 (с переменной X    DB   'X')  и части описания сегмента кода SC1. Модуль 2 должен содержать описание сегмента данных SD2 (с переменной Y   DB   'Y') и другой части описания сегмента данных SC2. 
Управление должен получить Модуль 1 и сразу передать управление в Модуль 2 командой JMP. 
В Модуле 2 следует поменять значения переменных X и Y, и вывести значение переменной Y (т.е. символ 'Y') по функции 2 DOS и выйти из программы по функции 4Ch команды INT 21h.
