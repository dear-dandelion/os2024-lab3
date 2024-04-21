<font size =6>**操作系统原理 实验三** `</font>`

## 个人信息

（此部分需补充完整）

【院系】计算机学院

【专业】计算机科学与技术

【学号】22336268

【姓名】许璟梵

## 实验题目

从实模式到保护模式

## 实验目的

1. 从16位的实模式跳转到32位的保护模式，然后在平坦模式下运行32位程序。
2. 学习如何使用I/O端口和硬件交互，为后面保护模式编程打下基础。

## 实验要求

1. 从外存中加载程序到内存中运行，用LBA方式读写硬盘。
2. 从实模式进入到保护模式。
3. 在保护模式下运行自定义的汇编程序。
4. 撰写实验报告。

## 实验方案

（此部分需补充完整）

1. Assignment 1
   1. 复现Example 1
   2. 将LBA28读取硬盘的方式换成CHS读取。LBA与CHS的转换方法是

      ```
      逻辑编号（即LBA地址） = （柱面编号×磁头数+磁头编号）×扇区数+扇区编号-1
      ```

      ```
      C：LBA/每磁道扇区数/磁头号+已知硬盘的柱面号
      H：LBA/每磁道扇区数mod磁头号+1
      S：LBAmod磁头号+1
      ```
2. Assignment 2
   1. 复现example 2，用gbd在进入保护模式的四个步骤上设置断点并分析。
3. Assignment 3
   1. 将Lab2-Assignment 4改为32位代码，在保护模式后执行自定义的汇编程序。将原16位的实模式代码改为32位保护模式代码，要实现将16位寄存器扩展位32位并去掉实模式中断。

包括：硬件或虚拟机配置方法、软件工具与作用、方案的思想、相关原理、程序流程、算法和数据结构、程序关键模块，结合代码与程序中的位置位置进行解释。不得抄袭，否则按作弊处理。

## 实验过程

（此部分需补充完整）

1. Assignment 1
   1. 复现Example 1。新建 `bootloader.asm`然后将lab2的 `mbr.asm`中输出hello world部分的代码放入。

      ```
      org 0x7e00
      [bits 16]
      mov ax, 0xb800
      mov gs, ax

      ;hello world
      mov ah, 0x01 ;蓝色
      mov al, 'H'
      mov [gs:2 * 0], ax

      mov al, 'e'
      mov [gs:2 * 1], ax

      mov al, 'l'
      mov [gs:2 * 2], ax

      mov al, 'l'
      mov [gs:2 * 3], ax

      mov al, 'o'
      mov [gs:2 * 4], ax

      mov al, ' '
      mov [gs:2 * 5], ax

      mov al, 'W'
      mov [gs:2 * 6], ax

      mov al, 'o'
      mov [gs:2 * 7], ax

      mov al, 'r'
      mov [gs:2 * 8], ax

      mov al, 'l'
      mov [gs:2 * 9], ax

      mov al, 'd'
      mov [gs:2 * 10], ax
      mov ah, 0x03 ;青色

      mov ecx, bootloader_tag_end - bootloader_tag
      mov ebx, 22
      mov esi, bootloader_tag
      output_bootloader_tag:
          mov al, [esi]
          mov word[gs:bx], ax
          inc esi
          add ebx,2
          loop output_bootloader_tag   
      jmp $ ; 死循环

      bootloader_tag db 'run bootloader'
      bootloader_tag_end:
      ```

      然后在 `mbr.asm`处放入使用LBA模式读取硬盘的代码，在mbr中加载bootloader到地址0x7e00。然后编译 `bootloader.asm`，写入硬盘起始编号为1的扇区，共有5个扇区。

      ```
      nasm -f bin bootloader.asm -o bootloader.bin
      dd if=bootloader.bin of=hd.img bs=512 count=5 seek=1 conv=notrunc
      ```

      `mbr.asm`也要重新编译和写入硬盘起始编号为0的扇区

      ```
      nasm -f bin mbr.asm -o mbr.bin
      dd if=mbr.bin of=hd.img bs=512 count=1 seek=0 conv=notrunc
      ```

      打开qemu

      ```
      qemu-system-i386 -hda hd.img -serial null -parallel stdio
      ```

      效果如下，需要注意的是，为了使 `hello world`和 `run bootloader`不重叠，所以后者在显存上的显示位置后移了11个字符![1713153261317](image/report/1713153261317.png)
   2. 将LBA28读取硬盘的方式换成CHS读取。将 `asm_read_hard_disk`函数内容改为：

      ```
      asm_read_hard_disk: 

        mov ch, 0 ; 0==柱面=lba/(63*18)
        mov dh, 0 ; 0==磁头=（lba/63)%18
        mov dl, 80h

        mov cl, al ; lba
        inc cl ; 扇区=lba+1

        mov ah, 02h
        mov al, 1
        int 13h  ;int13h中断
        add bx, 512 ; 缓冲区首地址+=512
        ret 
      ```

      剩余操作同1.1
2. Assignment 2
   1. 复现example 2后，首先依照Appendix中的教程生成符号表，然后使用qemu加载hd.img，此处我使用的是lab2中的硬盘

      ```
      qemu-system-i386 -s -S -hda hd.img -serial null -parallel stdio
      ```

      然后在另一个终端窗口打开gdb

      连接上qemu。

      ```
      target remote:1234
      ```

      在MBR的第一条指令处设置断点。

      ```
      b *0x7c00
      ```

      输入c执行到断点 `0x7c00`处暂停。

      ```
      c
      ```

      打开源代码窗口

      ```
      layout src
      ```

      加载符号表

      ```
      add-symbol-file mbr.symbol 0x7c00
      ```

      ![1713712094266](image/report/1713712094266.png)可以通过 `si`指令跳转到下一条指令，由此可以手动在进入保护模式的四个位置设置断点
   2. 步骤一，准备GDT。执行了 `lgdt [pgdt]`指令前后没有特定寄存器显示变化，因为lgdt操作的是GDTR（全局描述符寄存器），而非常规CPU寄存器。![1713712267981](image/report/1713712267981.png)
   3. 步骤二，打开第21根地址线。IN指令通过指定的端口号输入数据，OUT指令则是把CPU寄存器中存储的数据输出到指定端口号的端口![1713712356630](image/report/1713712356630.png)
   4. 步骤三，开启cr0的保护模式标志位。设置PE位，观察发现指令 `mov cr0, eax`前后寄存器cr0发生变化。cr0寄存器的位0就是保护模式的开关，设置PE位为1则进入保护模式。![1713712406596](image/report/1713712406596.png)![1713712460852](image/report/1713712460852.png)
   5. 步骤四，远跳转进入保护模式![1713712514288](image/report/1713712514288.png)
3. Assignment 3
   1. 修改16位寄存器为32位寄存器，又因为保护模式下实模式中断无法使用，所以去掉实模式中断，直接对显存进行操作。

      ```
      protect_mode_tag db 'enter protect mode'
      protect_mode_tag_end:

      mov ecx, 0
      mov dh, 2
      mov dl, 0
      mov ah, 0x07
      mov al, 48


      loop:
        call change
        call print_al
        call symmetry
        call delay
        jmp loop


      ; 函数功能：改变数字和颜色
      change:
        add ah, 3
        cmp al, '0'
        jl  set_0
        cmp al, '9'
        jge set_0

        inc al
        ret

        set_0:
          mov al, '0'
        ret ; 
      ; 函数功能：延迟一定时间
      delay:
        pushad
        mov ebx, 20000000 ; 设置需要延迟的时钟周期数
        delay_loop:
        dec ebx ; 浪费1个时钟周期
        jnz delay_loop ; 如果还有剩余时钟周期，则继续浪费
        popad
        ret ; 返回调用者

      print_al:
        pushad
        mov ebx, 0
        add bl, dh
        imul ebx, ebx, 80
        and edx, 0x000000ff  ;dl列数
        add ebx, edx
        imul ebx, ebx, 2
        mov [gs:ebx], ax
        popad
        ret

      symmetry:
        pushad
        sub dh, 24  ;对称位置
        neg dh
        sub dl, 79  
        neg dl

        mov ebx, 0  ;打印字符同print_al
        add bl, dh
        imul ebx, ebx, 80
        and edx, 0x000000ff  ;dl
        add ebx, edx
        imul ebx, ebx, 2
        mov [gs:ebx], ax
        popad
        call pos_change;改变位置
        ret

      pos_change:
        branch1: cmp ecx, 0 ;右下
          jne branch2

          b11: cmp dh, 24  ;行号24
          jne b12
          sub dh, 1
          add dl, 1
          mov ecx, 1 ;右上
          jmp end_1

          b12: cmp dl, 79 ;列号79
          jne b13
          sub dl, 1
          add dh, 1
          mov ecx, 3 ;左下
          jmp end_1

          b13: ;正常
          add dl, 1
          add dh, 1

          end_1:

          jmp end_if

        branch2: cmp ecx, 1 ;右上
          jne branch3

          b21: cmp dh, 0  ;行号0
          jne b22
          add dh, 1
          add dl, 1
          mov ecx, 0 ;右下
          jmp end_2

          b22: cmp dl, 79 ;列号79
          jne b23
          sub dl, 1
          sub dh, 1
          mov ecx, 2 ;左上
          jmp end_2

          b23: ;正常
          add dl, 1
          sub dh, 1

          end_2:

          jmp end_if

        branch3: cmp ecx, 2 ;左上
          jne branch4

          b31: cmp dh, 0  ;行号0
          jne b32
          add dh, 1
          sub dl, 1
          mov ecx, 3 ;左下
          jmp end_3

          b32: cmp dl, 0 ;列号0
          jne b33
          add dl, 1
          sub dh, 1
          mov ecx, 1 ;右上
          jmp end_3

          b33: ;正常
          sub dl, 1
          sub dh, 1

          end_3:

          jmp end_if

        branch4: cmp ecx, 3 ;左下

          b41: cmp dh, 24  ;行号24
          jne b42
          sub dh, 1
          sub dl, 1
          mov ecx, 2 ;左上
          jmp end_4

          b42: cmp dl, 0 ;列号0
          jne b43
          add dl, 1
          add dh, 1
          mov ecx, 0 ;右下
          jmp end_4

          b43: ;正常
          sub dl, 1
          add dh, 1

          end_4:
        end_if:

        ret
      ```

      将上述代码放到远跳转进入保护模式的代码之后![1713716087216](image/report/1713716087216.png)
   2. 为显示已进入保护模式，可将打印 `enter protect mode`的代码放在清屏之后。

包括：主要工具安装使用过程及截图结果、程序过程中的操作步骤、测试数据、输入及输出说明、遇到的问题及解决情况、关键功能或操作的截图结果。不得抄袭，否则按作弊处理。

## 实验总结

（此部分需补充完整）

在此次实验中，我完成了三个不同的assignment，每个都提供了深入理解计算机操作系统的机会。

在第一个assignment中，我复现了Example 1，并将LBA读取硬盘的方式改为CHS读取。这个任务要求我理解LBA（Logical Block Addressing）与CHS（Cylinder-Head-Sector）之间的转换关系，并在代码中实现这种转换。通过实践，我深入了解了磁盘访问的基本原理，包括磁道、磁头和扇区的概念。在复现example 1的过程中，将hello world的代码插入文件中的什么位置难到了我，在认真阅读 `mbr.asm`的代码并理解之后，成功解决这个问题。

在第二个assignment中，我复现了Example 2，并利用gdb在进入保护模式的四个步骤上设置断点并进行分析。这个任务要求我了解x86架构的保护模式，并使用调试工具来观察系统在进入保护模式时的行为。在复现example 2的过程中，由于我直接复制粘贴给出的代码进行运行，所以Linux自动给我创建了hd.img，但由于自动创建的hd.img容量太小，所以一直无法成功进入保护模式，最后我手动将硬盘改为lab2中使用的10mb的硬盘，才复现成功。

在第三个assignment中，我将Lab2-Assignment 4中的实模式代码改为32位保护模式代码，并在保护模式下执行自定义的汇编程序。这个任务要求我理解保护模式与实模式的区别，并学会如何将16位代码转换为32位代码并在保护模式下运行。从16位实模式改为32位保护模式的代码工作量比我想象的大得多，因为要替换16位的寄存器，并且原代码中的实模式中断需要全部替换，所以除了代码的基本架构外，基本上算是全部重写，并且，为了代码的可读性，还将原先代码封装成了三个函数循环调用。并且由于修改了实模式中断时，思维一时没能转变过来，所以花了很长一段时间才理解直接对显存操作的方式。

每人必需写一段，文字不少于500字，可以写心得体会、问题讨论与思考、新的设想、感言总结或提出建议等等。不得抄袭，否则按作弊处理。

## 参考文献

（如有要列出，包括网上资源）

[磁盘数据寻址方式（CHS与LBA相互转换）_将chs地址转换为lba-CSDN博客](https://blog.csdn.net/m0_46625346/article/details/123348885?spm=1001.2014.3001.5506)

[支持硬件输入输出的IN指令和OUT指令及测试输入和输出程序-CSDN博客](https://blog.csdn.net/m0_61961937/article/details/127216044?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522171371261016800197069937%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=171371261016800197069937&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduend~default-2-127216044-null-null.142^v100^pc_search_result_base6&utm_term=%E6%B1%87%E7%BC%96out%E6%8C%87%E4%BB%A4&spm=1018.2226.3001.4187)

[【一篇文章让你入门保护模式】-CSDN博客](https://blog.csdn.net/qq_51931826/article/details/126834464?ops_request_misc=&request_id=&biz_id=102&utm_term=cr0%E4%BF%9D%E6%8A%A4%E6%A8%A1%E5%BC%8F&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduweb~default-1-126834464.142^v100^pc_search_result_base6&spm=1018.2226.3001.4187)

[lab3 · 郑贵锋/SYSU-2021-Spring-Operating-System - 码云 - 开源中国 (gitee.com)](https://gitee.com/guifeng/sysu-2021-spring-operating-system/tree/main/lab3)
