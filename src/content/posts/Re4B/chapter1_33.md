---
title: "CH1.33 Pointers to functions"
published: 2026-12-03
description: "Pointers to functions and callbacks, using qsort() as the example, in MSVC and GCC"
author: "0xV3n0m"
category: "Re4B"
tags: ["Reverse Engineering", "Books", "Assembly"]
image: "/assets/img/reversee29.png"
draft: false
lang: "eng"

# Series configuration
type: "course"
series: "re4b"
seriesOrder: 42
seriesTitle: "Reverse Engineering for Beginners"
seriesDescription: "A beginner-friendly book covering x86/x64 reverse engineering through real compiler output and code patterns."
seriesImage: "/assets/img/RE4B.png"
---
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap" rel="stylesheet">
<div style="line-height:1.9; font-size:21px; direction:ltr;">
<h1 style="color:#9a3ba6; font-family: 'Press Start 2P', 'system-ui'"><b>1.33 Pointers to functions</b></h1>
<hr>

<p>
A pointer to a function, like any other pointer, is just an address of the beginning of the function in its code segment.
</p>
<p>
They are used a lot to call <b style="color:cornflowerblue;">callback functions</b>. Famous examples:
</p>
<ul>
<li><code style="color:chartreuse;">qsort()</code>, <code style="color:chartreuse;">atexit()</code> from the standard C library;</li>
<li>signals of *NIX operating systems;</li>
<li>starting a thread: <code style="color:chartreuse;">CreateThread()</code> (win32), <code style="color:chartreuse;">pthread_create()</code> (POSIX);</li>
<li>many win32 functions, like <code style="color:chartreuse;">EnumChildWindows()</code>;</li>
<li>many places in the Linux kernel, for example the filesystem drivers' functions are called through callbacks;</li>
<li>the GCC plugins' functions are also called through callbacks.</li>
</ul>
<p>
So the <code style="color:chartreuse;">qsort()</code> function is an implementation of quicksort in the standard C/C++ library. This function is able to sort anything, any data type, as long as you have a function that compares these two elements and <code style="color:chartreuse;">qsort()</code> is able to call it.
</p>
<p>
The comparison function can be defined like this:
</p>

```c
int (*compare)(const void *, const void *) // pointer to a function that takes two untyped pointers and returns an int
```

<p>
Let's use this example:
</p>

```c
/* ex3 Sorting ints with qsort */ // header comment: example 3, sorting ints with qsort

#include <stdio.h> // include the standard I/O header
#include <stdlib.h> // include the standard library header (it has qsort)

int comp(const void * _a, const void * _b) // comparison function: receives two untyped pointers
{
    const int *a=(const int *)_a; // cast the first pointer to a pointer to int
    const int *b=(const int *)_b; // cast the second pointer to a pointer to int

    if (*a==*b) // if the two values are equal
        return 0; // return 0 (equal)
    else // otherwise
        if (*a < *b) // if the first is smaller than the second
            return -1; // return -1 (first comes first)
        else // otherwise (the first is bigger)
            return 1; // return 1 (first comes after)
}

int main(int argc, char* argv[]) // program entry point
{
    int numbers[10]={1892,45,200,-98,4087,5,-12345,1087,88,-100000}; // array of 10 unsorted integers
    int i; // loop counter

    /* Sort the array */ // sort the array
    qsort(numbers,10,sizeof(int),comp) ; // qsort(array, element count, element size, comparison function)
    for (i=0;i<9;i++) // loop over the elements
        printf("Number = %d\n",numbers[ i ]) ; // print each number
    return 0; // return 0 (success)
}
```

<hr>

<h1 style="color:#9a3ba6; font-family: 'Press Start 2P', 'system-ui'"><b>1.33.1 MSVC</b></h1>
<hr>

<p>
Let's compile it in MSVC 2010 (some parts were removed for brevity) with the <code style="color:chartreuse;">/Ox</code> option:
</p>

```nasm
__a$ = 8                ; size = 4 // offset of the first argument, 4 bytes
__b$ = 12               ; size = 4 // offset of the second argument, 4 bytes

_comp PROC // start of the comp function
    mov eax, DWORD PTR __a$[esp-4] // load the first pointer (a) into EAX
    mov ecx, DWORD PTR __b$[esp-4] // load the second pointer (b) into ECX
    mov eax, DWORD PTR [eax] // load the value *a into EAX
    mov ecx, DWORD PTR [ecx] // load the value *b into ECX
    cmp eax, ecx // compare *a with *b
    jne SHORT $LN4@comp // if not equal, jump to label $LN4@comp
    xor eax, eax // set EAX to 0 (equal)
    ret 0 // return the result 0
$LN4@comp: // label: the values are different
    xor edx, edx // set EDX to 0
    cmp eax, ecx // compare *a with *b again
    setge dl // DL = 1 if *a >= *b, otherwise 0
    lea eax, DWORD PTR [edx+edx-1] // EAX = EDX*2-1, which gives 1 or -1
    ret 0 // return the result (1 or -1)
_comp ENDP // end of the comp function

_numbers$ = -40         ; size = 40 // offset of the numbers array, 40 bytes
_argc$ = 8              ; size = 4 // offset of argc, 4 bytes
_argv$ = 12             ; size = 4 // offset of argv, 4 bytes

_main PROC // start of the main function
    sub esp, 40                          ; 00000028H // allocate 40 bytes on the stack for the array
    push esi // save the ESI register
    push OFFSET _comp // push the address of the comp function (4th argument of qsort)
    push 4 // push the element size (3rd argument)
    lea eax, DWORD PTR _numbers$[esp+52] // load the address of the array into EAX
    push 10                              ; 0000000aH // push the element count (2nd argument)
    push eax // push the array address (1st argument)
    mov DWORD PTR _numbers$[esp+60], 1892      ; 00000764H // numbers[0] = 1892
    mov DWORD PTR _numbers$[esp+64], 45        ; 0000002dH // numbers[1] = 45
    mov DWORD PTR _numbers$[esp+68], 200       ; 000000c8H // numbers[2] = 200
    mov DWORD PTR _numbers$[esp+72], -98       ; ffffff9eH // numbers[3] = -98
    mov DWORD PTR _numbers$[esp+76], 4087      ; 00000ff7H // numbers[4] = 4087
    mov DWORD PTR _numbers$[esp+80], 5 // numbers[5] = 5
    mov DWORD PTR _numbers$[esp+84], -12345    ; ffffcfc7H // numbers[6] = -12345
    mov DWORD PTR _numbers$[esp+88], 1087      ; 0000043fH // numbers[7] = 1087
    mov DWORD PTR _numbers$[esp+92], 88        ; 00000058H // numbers[8] = 88
    mov DWORD PTR _numbers$[esp+96], -100000   ; fffe7960H // numbers[9] = -100000
    call _qsort // call qsort
    add esp, 16                          ; 00000010H // clean the 4 arguments (16 bytes) off the stack
    ... // (the rest was omitted)
```

<p>
Nothing surprising so far. As a fourth argument, the address of the label <code style="color:chartreuse;">_comp</code> is passed, which is just the place where the <code style="color:chartreuse;">comp()</code> function is located, or in other words, the address of the first instruction of that function.
</p>
<p>
How does <code style="color:chartreuse;">qsort()</code> call it?
</p>
<p>
Let's look at this function, located in <code style="color:chartreuse;">MSVCR80.DLL</code> (a DLL of MSVC containing the standard C library functions):
</p>

```nasm
.text:7816CBF0 ; void __cdecl qsort(void *, unsigned int, unsigned int, int (__cdecl *)(const void *, const void *)) // qsort's prototype
.text:7816CBF0 public _qsort // qsort is a public symbol
.text:7816CBF0 _qsort proc near // start of the qsort function
.text:7816CBF0
.text:7816CBF0 lo       = dword ptr -104h // local variable: low bound
.text:7816CBF0 hi       = dword ptr -100h // local variable: high bound
.text:7816CBF0 var_FC   = dword ptr -0FCh // local variable (unnamed)
.text:7816CBF0 stkptr   = dword ptr -0F8h // local variable: stack pointer
.text:7816CBF0 lostk    = dword ptr -0F4h // local array: low bounds stack
.text:7816CBF0 histk    = dword ptr -7Ch // local array: high bounds stack
.text:7816CBF0 base     = dword ptr 4 // argument 1: array base address
.text:7816CBF0 num      = dword ptr 8 // argument 2: number of elements
.text:7816CBF0 width    = dword ptr 0Ch // argument 3: element size
.text:7816CBF0 comp     = dword ptr 10h // argument 4: the comparison function pointer
.text:7816CBF0
.text:7816CBF0 sub esp, 100h // allocate 256 bytes for local variables
....
.text:7816CCE0 loc_7816CCE0:                  ; CODE XREF: _qsort+B1 // label, referenced from _qsort+B1
.text:7816CCE0    shr eax, 1 // divide EAX by 2
.text:7816CCE2    imul eax, ebp // multiply by the element size
.text:7816CCE5    add eax, ebx // add the base address
.text:7816CCE7    mov edi, eax // save the result (the middle element's address) in EDI
.text:7816CCE9    push edi // push the second argument for comp
.text:7816CCEA    push ebx // push the first argument for comp
.text:7816CCEB    call [esp+118h+comp] // call the comparison function through the pointer
.text:7816CCF2    add esp, 8 // clean the 2 arguments (8 bytes) off the stack
.text:7816CCF5    test eax, eax // test the result of comp
.text:7816CCF7    jle short loc_7816CD04 // if the result <= 0, jump to loc_7816CD04
```

<p>
<code style="color:chartreuse;">comp</code> is the fourth argument of the function. Here the control is transferred to the address in the <code style="color:chartreuse;">comp</code> argument. Before that, two arguments are prepared for <code style="color:chartreuse;">comp()</code>. And its result is checked after it runs.
</p>
<p>
That is why using pointers to functions is <b style="color:cornflowerblue;">dangerous</b>. First of all, if you call <code style="color:chartreuse;">qsort()</code> with a wrong function pointer, <code style="color:chartreuse;">qsort()</code> may transfer the control flow to a wrong point, the process may crash, and this bug will be hard to find.
</p>
<p>
The second reason is that the types of the callback functions must match strictly, calling a wrong function with wrong arguments of wrong types can lead to serious problems. But the crash is not the problem here, the problem is how to determine the cause of the crash, because the compiler may stay silent about the potential problems at compile time.
</p>

<hr>

<h2 style="color:crimson; font-family: 'Press Start 2P', 'system-ui'">MSVC + x32dbg</h2>

<p>
Let's load our example in X32dbg and put a breakpoint on <code style="color:chartreuse;">comp()</code>. We will be able to see how the values are compared at the first call of <code style="color:chartreuse;">comp()</code>:
</p>
<img src="/assets/img/pointer1.png" alt="pointer1.png" style="display:block; margin:20px auto; border-radius:12px; max-width:80%;">
<p>
The X32dbg shows the values being compared in the window under the code window, for convenience. We can also see that the SP points to the RA, which is the place where the <code style="color:chartreuse;">qsort()</code> function is (located in <code style="color:chartreuse;">ucrtbase.dll</code>).
</p>
<p>
By tracing (F8) until the <code style="color:chartreuse;">RETN</code> instruction, and then pressing F8 one more time, we return to the <code style="color:chartreuse;">qsort()</code> function:
</p>
<img src="/assets/img/pointer2.png" alt="pointer2.png" style="display:block; margin:20px auto; border-radius:12px; max-width:80%;">
<p>
That was a call to the comparison function.
</p>
<p>
And this is also a screenshot of the moment of the second call to <code style="color:chartreuse;">comp()</code>, now the values that must be compared are different:
</p>
<img src="/assets/img/pointer3.png" alt="pointer3.png" style="display:block; margin:20px auto; border-radius:12px; max-width:80%;">

<hr>

<h2 style="color:crimson; font-family: 'Press Start 2P', 'system-ui'">MSVC + tracer</h2>

<p>
Let's also see which pairs are compared. These ten numbers are being sorted: 1892, 45, 200, -98, 4087, 5, -12345, 1087, 88, -100000.
</p>
<p>
We got the address of the first <code style="color:chartreuse;">CMP</code> instruction in <code style="color:chartreuse;">comp()</code>, which is <code style="color:chartreuse;">0x0040100C</code>, and we put a breakpoint on it:
</p>

```
tracer.exe -l:17_1.exe bpx=17_1.exe!0x0040100C // run the tracer on 17_1.exe with a breakpoint (bpx) at address 0x0040100C
```

<p>
Now we get some information about the registers at the breakpoint:
</p>

```nasm
PID=4336|New process 17_1.exe // a new process 17_1.exe started with this PID
(0) 17_1.exe!0x40100c // breakpoint 0 was hit at this address
EAX=0x00000764 EBX=0x0051f7c8 ECX=0x00000005 EDX=0x00000000 // general registers (EAX = 1892, ECX = 5)
ESI=0x0051f7d8 EDI=0x0051f7b4 EBP=0x0051f794 ESP=0x0051f67c // index, base and stack registers
EIP=0x0028100c // instruction pointer
FLAGS=IF // flags: interrupt flag
(0) 17_1.exe!0x40100c // breakpoint 0 was hit again
EAX=0x00000005 EBX=0x0051f7c8 ECX=0xfffe7960 EDX=0x00000000 // general registers (EAX = 5, ECX = -100000)
ESI=0x0051f7d8 EDI=0x0051f7b4 EBP=0x0051f794 ESP=0x0051f67c // index, base and stack registers
EIP=0x0028100c // instruction pointer
FLAGS=PF ZF IF // flags: parity, zero, interrupt
(0) 17_1.exe!0x40100c // breakpoint 0 was hit again
EAX=0x00000764 EBX=0x0051f7c8 ECX=0x00000005 EDX=0x00000000 // general registers (EAX = 1892, ECX = 5)
ESI=0x0051f7d8 EDI=0x0051f7b4 EBP=0x0051f794 ESP=0x0051f67c // index, base and stack registers
EIP=0x0028100c // instruction pointer
FLAGS=CF PF ZF IF // flags: carry, parity, zero, interrupt
... // (the rest was omitted)
```

<p>
Let's filter the <code style="color:chartreuse;">EAX</code> and <code style="color:chartreuse;">ECX</code> and we will get the following:
</p>

```nasm
EAX=0x00000764 ECX=0x00000005 // pair 1: 1892 and 5
EAX=0x00000005 ECX=0xfffe7960 // pair 2: 5 and -100000
EAX=0x00000764 ECX=0x00000005 // pair 3: 1892 and 5
EAX=0x0000002d ECX=0x00000005 // pair 4: 45 and 5
EAX=0x00000058 ECX=0x00000005 // pair 5: 88 and 5
EAX=0x0000043f ECX=0x00000005 // pair 6: 1087 and 5
EAX=0xffffcfc7 ECX=0x00000005 // pair 7: -12345 and 5
EAX=0x000000c8 ECX=0x00000005 // pair 8: 200 and 5
EAX=0xffffff9e ECX=0x00000005 // pair 9: -98 and 5
EAX=0x00000ff7 ECX=0x00000005 // pair 10: 4087 and 5
EAX=0x00000ff7 ECX=0x00000005 // pair 11: 4087 and 5
EAX=0xffffff9e ECX=0x00000005 // pair 12: -98 and 5
EAX=0xffffff9e ECX=0x00000005 // pair 13: -98 and 5
EAX=0xffffcfc7 ECX=0xfffe7960 // pair 14: -12345 and -100000
EAX=0x00000005 ECX=0xffffcfc7 // pair 15: 5 and -12345
EAX=0xffffff9e ECX=0x00000005 // pair 16: -98 and 5
EAX=0xffffcfc7 ECX=0xfffe7960 // pair 17: -12345 and -100000
EAX=0xffffff9e ECX=0xffffcfc7 // pair 18: -98 and -12345
EAX=0xffffcfc7 ECX=0xfffe7960 // pair 19: -12345 and -100000
EAX=0x000000c8 ECX=0x00000ff7 // pair 20: 200 and 4087
EAX=0x0000002d ECX=0x00000ff7 // pair 21: 45 and 4087
EAX=0x0000043f ECX=0x00000ff7 // pair 22: 1087 and 4087
EAX=0x00000058 ECX=0x00000ff7 // pair 23: 88 and 4087
EAX=0x00000764 ECX=0x00000ff7 // pair 24: 1892 and 4087
EAX=0x000000c8 ECX=0x00000764 // pair 25: 200 and 1892
EAX=0x0000002d ECX=0x00000764 // pair 26: 45 and 1892
EAX=0x0000043f ECX=0x00000764 // pair 27: 1087 and 1892
EAX=0x00000058 ECX=0x00000764 // pair 28: 88 and 1892
EAX=0x000000c8 ECX=0x00000058 // pair 29: 200 and 88
EAX=0x0000002d ECX=0x000000c8 // pair 30: 45 and 200
EAX=0x0000043f ECX=0x000000c8 // pair 31: 1087 and 200
EAX=0x000000c8 ECX=0x00000058 // pair 32: 200 and 88
EAX=0x0000002d ECX=0x000000c8 // pair 33: 45 and 200
EAX=0x0000002d ECX=0x00000058 // pair 34: 45 and 88
```

<p>
These are <b style="color:cornflowerblue;">34 pairs</b>. That means the quicksort algorithm needs <b style="color:cornflowerblue;">34 comparison operations</b> to sort these ten numbers.
</p>

<hr>

<h1 style="color:#9a3ba6; font-family: 'Press Start 2P', 'system-ui'"><b>1.33.2 GCC</b></h1>
<hr>

<p>
There will not be a big difference:
</p>
<p>
Listing 1.368: GCC
</p>

```nasm
lea eax, [esp+40h+var_28] // load the address of the array into EAX
mov [esp+40h+var_40], eax // store it as the first argument of qsort
mov [esp+40h+var_28], 764h // array[0] = 1892
mov [esp+40h+var_24], 2Dh // array[1] = 45
mov [esp+40h+var_20], 0C8h // array[2] = 200
mov [esp+40h+var_1C], 0FFFFFF9Eh // array[3] = -98
mov [esp+40h+var_18], 0FF7h // array[4] = 4087
mov [esp+40h+var_14], 5 // array[5] = 5
mov [esp+40h+var_10], 0FFFFCFC7h // array[6] = -12345
mov [esp+40h+var_C], 43Fh // array[7] = 1087
mov [esp+40h+var_8], 58h // array[8] = 88
mov [esp+40h+var_4], 0FFFE7960h // array[9] = -100000
mov [esp+40h+var_34], offset comp // fourth argument: the address of comp
mov [esp+40h+var_38], 4 // third argument: element size 4
mov [esp+40h+var_3C], 0Ah // second argument: element count 10
call _qsort // call qsort
```

<p>
The <code style="color:chartreuse;">comp()</code> function:
</p>

```nasm
public comp // comp is a public symbol
comp proc near // start of the comp function

arg_0 = dword ptr 8 // first argument offset
arg_4 = dword ptr 0Ch // second argument offset

push ebp // save the old frame pointer
mov ebp, esp // set the new frame pointer
mov eax, [ebp+arg_4] // load the second pointer (b) into EAX
mov ecx, [ebp+arg_0] // load the first pointer (a) into ECX
mov edx, [eax] // load the value *b into EDX
xor eax, eax // set EAX to 0
cmp [ecx], edx // compare *a with *b
jnz short loc_8048458 // if not equal, jump to loc_8048458
pop ebp // restore the old frame pointer
retn // return (EAX = 0)
loc_8048458: // label: the values are different
setnl al // AL = 1 if *a >= *b, otherwise 0
movzx eax, al // extend AL to EAX
lea eax, [eax+eax-1] // EAX = EAX*2-1, which gives 1 or -1
pop ebp // restore the old frame pointer
retn // return the result
comp endp // end of the comp function
```

<p>
The (implementation) of <code style="color:chartreuse;">qsort()</code> is in <code style="color:chartreuse;">libc.so.6</code> and it is actually just a <b style="color:cornflowerblue;">wrapper</b> for <code style="color:chartreuse;">qsort_r()</code>.
</p>
<p>
Which in turn calls <code style="color:chartreuse;">quicksort()</code>, in which our function is called through a passed pointer:
</p>
<p>
<b>Listing 1.369:</b> (file <code style="color:chartreuse;">libc.so.6</code>, glibc version — 2.10.1)
</p>

```nasm
... // (omitted)
.text:0002DDF6 mov edx, [ebp+arg_10] // load the extra argument into EDX
.text:0002DDF9 mov [esp+4], esi // put the second element's pointer in the second argument slot
.text:0002DDFD mov [esp], edi // put the first element's pointer in the first argument slot
.text:0002DE00 mov [esp+8], edx // put the extra argument in the third slot
.text:0002DE04 call [ebp+arg_C] // call the comparison function through the pointer
... // (omitted)
```

<p>
Clearly, we have the source code of the first example, so we were able to put a breakpoint (<code style="color:chartreuse;">b</code>) on the line number (11, the line where the first comparison happens).
</p>
<p>
And we also must compile the example with debugging information (<code style="color:chartreuse;">-g</code>), so that the table containing the addresses and the corresponding line numbers is present.
</p>
<p>
We can also print the values using the variable names (<code style="color:chartreuse;">p</code>): the debugging information also tells us which register and/or local stack element holds which variable.
</p>
<p>
We can also see the stack (<code style="color:chartreuse;">bt</code>) and discover that there is an intermediate function called <code style="color:chartreuse;">msort_with_tmp()</code> used in Glibc.
</p>
<p>
<b>Listing 1.370: GDB session</b>
</p>

```nasm
dennis@ubuntuvm:~/polygon$ gcc 17_1.c -g // compile the source with debugging information
dennis@ubuntuvm:~/polygon$ gdb ./a.out // start GDB on the compiled program
GNU gdb (GDB) 7.6.1-ubuntu // GDB version banner
Copyright (C) 2013 Free Software Foundation, Inc. // copyright line
... // (omitted)
Reading symbols from /home/dennis/polygon/a.out...done. // symbols were loaded
(gdb) b 17_1.c:11 // put a breakpoint at line 11 of the file
Breakpoint 1 at 0x804845f: file 17_1.c, line 11. // GDB confirms the breakpoint address
(gdb) run // run the program
Starting program: /home/dennis/polygon/./a.out // the program started
Breakpoint 1, comp (_a=0xbffff0f8, _b=_b@entry=0xbffff0fc) at 17_1.c:11 // breakpoint hit inside comp
11 if (*a==*b) // the current source line
(gdb) p *a // print the value that a points to
$1 = 1892 // the value is 1892
(gdb) p *b // print the value that b points to
$2 = 45 // the value is 45
(gdb) c // continue running
Continuing. // the program continues
Breakpoint 1, comp (_a=0xbffff104, _b=_b@entry=0xbffff108) at 17_1.c:11 // breakpoint hit again
11 if (*a==*b) // the current source line
(gdb) p *a // print the value that a points to
$3 = -98 // the value is -98
(gdb) p *b // print the value that b points to
$4 = 4087 // the value is 4087
(gdb) bt // print the call stack (backtrace)
#0 comp (_a=0xbffff0f8, _b=_b@entry=0xbffff0fc) at 17_1.c:11 // frame 0: the comp function
#1 0xb7e42872 in msort_with_tmp (p=p@entry=0xbffff07c, b=b@entry=0xbffff0f8, n=n@entry=2) at msort.c:65 // frame 1: merge sort of 2 elements
#2 0xb7e4273e in msort_with_tmp (n=2, b=0xbffff0f8, p=0xbffff07c) at msort.c:45 // frame 2: recursive call
#3 msort_with_tmp (p=p@entry=0xbffff07c, b=b@entry=0xbffff0f8, n=n@entry=5) at msort.c:53 // frame 3: merge sort of 5 elements
#4 0xb7e4273e in msort_with_tmp (n=5, b=0xbffff0f8, p=0xbffff07c) at msort.c:45 // frame 4: recursive call
#5 msort_with_tmp (p=p@entry=0xbffff07c, b=b@entry=0xbffff0f8, n=n@entry=10) at msort.c:53 // frame 5: merge sort of 10 elements
#6 0xb7e42cef in msort_with_tmp (n=10, b=0xbffff0f8, p=0xbffff07c) at msort.c:45 // frame 6: recursive call
#7 __GI_qsort_r (b=b@entry=0xbffff0f8, n=n@entry=10, s=s@entry=4, cmp=cmp@entry=0x804844d <comp>, arg=arg@entry=0x0) at msort.c:297 // frame 7: qsort_r with the comp pointer
#8 0xb7e42dcf in __GI_qsort (b=0xbffff0f8, n=10, s=4, cmp=0x804844d <comp>) at msort.c:307 // frame 8: qsort
#9 0x0804850d in main (argc=1, argv=0xbffff1c4) at 17_1.c:26 // frame 9: main calls qsort
(gdb) // GDB prompt, waiting for a command
```

<hr>

<h2 style="color:crimson; font-family: 'Press Start 2P', 'system-ui'">GCC + GDB (no source code)</h2>

<p>
But many times there is no source code at all, so we were able to disassemble the <code style="color:chartreuse;">comp()</code> function (with the <code style="color:chartreuse;">disas</code> command), find the first <code style="color:chartreuse;">CMP</code> instruction, and put a breakpoint (<code style="color:chartreuse;">b</code>) on this address.
</p>
<p>
At every breakpoint, we dump all the contents of the registers (<code style="color:chartreuse;">info registers</code>). The stack information is available too (<code style="color:chartreuse;">bt</code>), but partially: there is no line number information for <code style="color:chartreuse;">comp()</code>.
</p>
<p>
<b>Listing 1.371: GDB session</b>
</p>

```nasm
dennis@ubuntuvm:~/polygon$ gcc 17_1.c // compile the source without debugging information
dennis@ubuntuvm:~/polygon$ gdb ./a.out // start GDB on the compiled program
GNU gdb (GDB) 7.6.1-ubuntu // GDB version banner
Copyright (C) 2013 Free Software Foundation, Inc. // copyright line
... // (omitted)
Reading symbols from /home/dennis/polygon/a.out...(no debugging symbols found)...done. // no debugging symbols
(gdb) set disassembly-flavor intel // use Intel syntax for disassembly
(gdb) disas comp // disassemble the comp function
Dump of assembler code for function comp: // start of the disassembly
   0x0804844d <+0>:     push ebp // save the old frame pointer
   0x0804844e <+1>:     mov ebp,esp // set the new frame pointer
   0x08048450 <+3>:     sub esp,0x10 // allocate 16 bytes for local variables
   0x08048453 <+6>:     mov eax,DWORD PTR [ebp+0x8] // load the first argument (_a)
   0x08048456 <+9>:     mov DWORD PTR [ebp-0x8],eax // store it in the local variable a
   0x08048459 <+12>:    mov eax,DWORD PTR [ebp+0xc] // load the second argument (_b)
   0x0804845c <+15>:    mov DWORD PTR [ebp-0x4],eax // store it in the local variable b
   0x0804845f <+18>:    mov eax,DWORD PTR [ebp-0x8] // load the pointer a
   0x08048462 <+21>:    mov edx,DWORD PTR [eax] // load the value *a into EDX
   0x08048464 <+23>:    mov eax,DWORD PTR [ebp-0x4] // load the pointer b
   0x08048467 <+26>:    mov eax,DWORD PTR [eax] // load the value *b into EAX
   0x08048469 <+28>:    cmp edx,eax // compare *a with *b
   0x0804846b <+30>:    jne 0x8048474 <comp+39> // if not equal, jump to comp+39
   0x0804846d <+32>:    mov eax,0x0 // set the return value to 0
   0x08048472 <+37>:    jmp 0x804848e <comp+65> // jump to the end of the function
   0x08048474 <+39>:    mov eax,DWORD PTR [ebp-0x8] // load the pointer a
   0x08048477 <+42>:    mov edx,DWORD PTR [eax] // load the value *a into EDX
   0x08048479 <+44>:    mov eax,DWORD PTR [ebp-0x4] // load the pointer b
   0x0804847c <+47>:    mov eax,DWORD PTR [eax] // load the value *b into EAX
   0x0804847e <+49>:    cmp edx,eax // compare *a with *b again
   0x08048480 <+51>:    jge 0x8048489 <comp+60> // if *a >= *b, jump to comp+60
   0x08048482 <+53>:    mov eax,0xffffffff // set the return value to -1
   0x08048487 <+58>:    jmp 0x804848e <comp+65> // jump to the end of the function
   0x08048489 <+60>:    mov eax,0x1 // set the return value to 1
   0x0804848e <+65>:    leave // restore the stack frame
   0x0804848f <+66>:    ret // return to the caller
End of assembler dump. // end of the disassembly
(gdb) b *0x08048469 // put a breakpoint at this address (the first CMP)
Breakpoint 1 at 0x8048469 // GDB confirms the breakpoint
(gdb) run // run the program
Starting program: /home/dennis/polygon/./a.out // the program started
Breakpoint 1, 0x08048469 in comp () // breakpoint hit inside comp
(gdb) info registers // print all the registers
eax            0x2d                45 // EAX = 45
ecx            0xbffff0f8          -1073745672 // ECX = address of the first element
edx            0x764               1892 // EDX = 1892
ebx            0xb7fc0000          -1208221696 // EBX
esp            0xbfffeeb8          0xbfffeeb8 // stack pointer
ebp            0xbfffeec8          0xbfffeec8 // frame pointer
esi            0xbffff0fc          -1073745668 // ESI = address of the second element
edi            0xbffff010          -1073745904 // EDI
eip            0x8048469           0x8048469 <comp+28> // instruction pointer, at comp+28
eflags         0x286               [ PF SF IF ] // flags: parity, sign, interrupt
cs             0x73                115 // code segment
ss             0x7b                123 // stack segment
ds             0x7b                123 // data segment
es             0x7b                123 // extra segment
fs             0x0                 0 // FS segment
gs             0x33                51 // GS segment
(gdb) c // continue running
Continuing. // the program continues
Breakpoint 1, 0x08048469 in comp () // breakpoint hit again
(gdb) info registers // print all the registers
eax            0xff7               4087 // EAX = 4087
ecx            0xbffff104          -1073745660 // ECX = address of the first element
edx            0xffffff9e         -98 // EDX = -98
ebx            0xb7fc0000          -1208221696 // EBX
esp            0xbfffee58          0xbfffee58 // stack pointer
ebp            0xbfffee68          0xbfffee68 // frame pointer
esi            0xbffff108          -1073745656 // ESI = address of the second element
edi            0xbffff010          -1073745904 // EDI
eip            0x8048469           0x8048469 <comp+28> // instruction pointer, at comp+28
eflags         0x282               [ SF IF ] // flags: sign, interrupt
cs             0x73                115 // code segment
ss             0x7b                123 // stack segment
ds             0x7b                123 // data segment
es             0x7b                123 // extra segment
fs             0x0                 0 // FS segment
gs             0x33                51 // GS segment
(gdb) c // continue running
Continuing. // the program continues
Breakpoint 1, 0x08048469 in comp () // breakpoint hit again
(gdb) info registers // print all the registers
eax            0xffffff9e         -98 // EAX = -98
ecx            0xbffff100          -1073745664 // ECX = address of the first element
edx            0xc8               200 // EDX = 200
ebx            0xb7fc0000          -1208221696 // EBX
esp            0xbfffeeb8          0xbfffeeb8 // stack pointer
ebp            0xbfffeec8          0xbfffeec8 // frame pointer
esi            0xbffff104          -1073745660 // ESI = address of the second element
edi            0xbffff010          -1073745904 // EDI
eip            0x8048469           0x8048469 <comp+28> // instruction pointer, at comp+28
eflags         0x286               [ PF SF IF ] // flags: parity, sign, interrupt
cs             0x73                115 // code segment
ss             0x7b                123 // stack segment
ds             0x7b                123 // data segment
es             0x7b                123 // extra segment
fs             0x0                 0 // FS segment
gs             0x33                51 // GS segment
(gdb) bt // print the call stack (backtrace)
#0 0x08048469 in comp () // frame 0: the comp function, no line info
#1 0xb7e42872 in msort_with_tmp (p=p@entry=0xbffff07c, b=b@entry=0xbffff0f8, n=n@entry=2) at msort.c:65 // frame 1: merge sort of 2 elements
#2 0xb7e4273e in msort_with_tmp (n=2, b=0xbffff0f8, p=0xbffff07c) at msort.c:45 // frame 2: recursive call
#3 msort_with_tmp (p=p@entry=0xbffff07c, b=b@b@entry=0xbffff0f8, n=n@entry=5) at msort.c:53 // frame 3: merge sort of 5 elements
#4 0xb7e4273e in msort_with_tmp (n=5, b=0xbffff0f8, p=0xbffff07c) at msort.c:45 // frame 4: recursive call
#5 msort_with_tmp (p=p@entry=0xbffff07c, b=b@entry=0xbffff0f8, n=n@entry=10) at msort.c:53 // frame 5: merge sort of 10 elements
#6 0xb7e42cef in msort_with_tmp (n=10, b=0xbffff0f8, p=0xbffff07c) at msort.c:45 // frame 6: recursive call
#7 __GI_qsort_r (b=b@entry=0xbffff0f8, n=n@entry=10, s=s@entry=4, cmp=cmp@entry=0x804844d <comp>, arg=arg@entry=0x0) at msort.c:297 // frame 7: qsort_r with the comp pointer
#8 0xb7e42dcf in __GI_qsort (b=0xbffff0f8, n=10, s=4, cmp=0x804844d <comp>) at msort.c:307 // frame 8: qsort
#9 0x0804850d in main () at 17_1.c:26 // frame 9: main calls qsort
```

<hr>

<h1 style="color:#9a3ba6; font-family: 'Press Start 2P', 'system-ui'"><b>1.33.3 Danger of pointers to functions</b></h1>
<hr>

<p>
As we see, the <code style="color:chartreuse;">qsort()</code> function expects a pointer to a function that takes two <code style="color:chartreuse;">void*</code> arguments and returns an integer. If you have several comparison functions in your code (one compares strings, another compares integers, etc.), it is very easy to mix them up. You could try to sort an array of strings using a function that compares integers, and the compiler will not warn you about the bug.
</p>

</div>
