# Operating Systems

# **SoftWare de Sistemas**

[https://gsyc.urjc.es/jmplaza/sw.sistemas/](https://gsyc.urjc.es/jmplaza/sw.sistemas/)


## ***Concepts Summary***

## **Sistemas Operativos:** 

Programa que maneja el ***HardWare*** de la Computadora.  
User >> SO >> Computer  
	- *Convenient/Efficient*  
	- *“Computer-Government”: Provides an environment for apps to run on.*  
Operating system: is ***software*** that

1. **Manages** the computer **hardware**.  
2. Provide an **environment** for application programs to run.   
3. **Interface** to the computer system it provides to the human user.

		

### **Hardware:** 
- Central Processing Unit (**CPU**)  
- Memoria  
- Input/Output devices (**I/O**)

### **User View:**  
- **PC**: 
  - **Ease Of Use**  
  - +performance  
  - –resource utilization  
  - Single user experience

- **Mainframe/Minicomputer:**  
  - Same computer with terminals.  
  - Shared resources and information  
  - –resource utilization

## **Workstation - Servers** 

### **System View:** 

####  **OS :**  
- Resource Allocator (manager)  
- Control program  
- +Program running **ALL TIME** in the computer (**Kernel**)  
   - +System Programs (in Main Memory)  
   - +Application programs  
   - +Middleware

##### **Read-Only Memory (ROM) / Firmware >>  Bootstrap Program >> Locate and load KERNEL >> System Processes/Daemons >> System Booted (Expects an event)** 


### **Event >> Interrupt (HW V SW)**  
- HW >> CPU  
- SW >> System Call (Monitor Call) >> CPU

### **CPU >> Interrupt Vector [Addresses]** 

---

# ***Storage Structure*** 

```mermaid
sequenceDiagram
    participant Alice as Main Memory
    participant John as Secondary Memory
    participant Bob as External Disk
    Alice->>+John: Cheaper
    John->>+Bob: Cheaper
    Bob-->>-John: Faster
    John-->>-Alice: Faster
```

CPU loads from Memory.   
All programs must be stored in memory.  
General purpose computers run from rewritable memory (main memory)(**Random Access Momory / RAM**)	  
**Read Only Memory (ROM)** cannot be changed:   
Static Programs   
- Bootstrap  
- Game Cartridge  
Electrically Erasable Programmable Read Only (**EEPROM**) Can’t be changed often:  
- Mostly Static Programs  
  Smartphones’ Factory-installed Programs

Memory | Array of Bytes	| +address  
------ | -------------- | ---------
 | <<load        | to CPU register  
 | >>store	|			

Instruction [Execution Cycle (Von Neumann)]  
 - memory >> instruction register  -> Decoded

 

## **Main Memory**  

**Small**  

***Volatile*** (power off = memory loss)
  
For a computer to do its job of executing programs, the programs must be in  
main memory.  
 
Main memory is the only **large storage area** that the processor  
can access directly.   

*Array of bytes*, ranging in size from millions to billions.   

Each byte in memory has its own **address**.   

The main memory is usually a **volatile** storage device that loses its contents when power is turned off or lost. 

### **Secondary Storage** 

Magnetic Disk: Storage for both programs and data. Source/Destination  

Register < cache < main memory < solid-state disk(non volatile) < magnetic disk < optical disk < magnetic tapes...  

Most computer systems provide ***secondary storage*** as an extension of main memory.   

**Nonvolatile** storage that is capable of holding large quantities of data permanently.   

The most common device is a **magnetic disk**, for both programs and data.  

The wide variety of storage systems:

*  Hierarchy according to **speed** and **cost**.   
* The **higher levels** are expensive, but they are fast.   
* As we move down the hierarchy, the cost per bit generally decreases  
* The access time generally increases.


---

# ***I/O Structure***  

***Device Controller***:  
- Small Computer Interface Systems (SCIS)  
- Common bus  
Device Driver: Understands the device

Device Loads registers to Controller; Controller examines content; Controller determines action to take; Controller transfers data from device to Local Buffer; Device Controller interrupts to communicate Finish to Device Driver; Device Driver returns control to Operating System (Returns data or access to data if read).  
   
Or Device Driver returns status information.

Interrupt Driven : Small amounts of data. One stop per byte.

Direct Memory Access (DMA):   
Set up (Pointers, buffers…) and transfers block of data.   
- No CPU  
- One stop per block.

	  
ruta | Dirección absoluta
-- | --  
descriptor | Alias numérico  
proceso | Programa en ejecución, vivo.


---

# ***Computer System Architecture***  

Several different **strategies** for designing a computer system.

## **Single Processor System:** {#single-processor-system:}

Only one processor  
- One main CPU

## **Multiprocessor System:** {#multiprocessor-system:}

Two or more processors that **share physical memory and peripheral** devices  
The most common multiprocessor design is symmetric multiprocessing (or SMP) where all processors are considered peers and run independently of one another.

- Parallel Systems  
- Multicore Systems  
- Share: Bus, clock, memory, peripheral devices…

1. Increased Throughput  
2. Economy of scale  
3. Reliability

- Graceful Degradation/Fault tolerant

Types:

1. Asymmetric Multiprocessing: Processor \<\< Task  
   1. Boss Processor  
      1. Schedules  
      2. Allocates Work  
   2. Worker  
      1. Look to the boss for instructions  
      2. Or have Tasks  
2. Symmetric Multiprocessing (SMP)  
   1. Peers  
   2. Own Registers  
   3. Private-Local Caché  
   4. Share Physical Memory  
3. MultiCore  
   1. Same chip  
4. Blade Servers  
   1. Every Board has it’s own SO  
   2. same chassis  
5. Clustered System  
   1. High Availability  
   2. BeoWulf Clusters  
      1. PCs via LAN

Clustered systems are a specialized form of multiprocessor systems and consist of multiple computer systems connected by a local-area network.

# ***Operating System Structure*** {#operating-system-structure}

Provides the **environment** for programs.

To best utilize the CPU, modern operating systems employ **multiprogramming**, which allows several jobs to be in memory at the same time, thus ensuring that the CPU always has a job to execute. Time-sharing systems are an extension of multiprogramming wherein CPU scheduling algorithms rapidly switch between jobs, thus providing the illusion that each job is running concurrently.

The operating system must ensure correct operation of the computer system. To prevent user programs from interfering with the proper operation of the system, the hardware has two modes: user mode and kernel mode. Various  
instructions (such as I/O instructions and halt instructions) are privileged and  
can be executed only in kernel mode. The memory in which the operating  
system resides must also be protected from modification by the user. A timer  
prevents infinite loops. These facilities (dual mode, privileged instructions,  
memory protection, and timer interrupt) are basic building blocks used by  
operating systems to achieve correct operation.  

**A process** (or job) is the fundamental unit of work in an operating system.  
Process management includes creating and deleting processes and providing  
mechanisms for processes to communicate and synchronize with each other.  
An operating system manages memory by keeping track of what parts of  
memory are being used and by whom. The operating system is also responsible  
for dynamically allocating and freeing memory space. Storage space is also  
managed by the operating system; this includes providing file systems for  
representing files and directories and managing space on mass-storage devices.  

Operating systems must also be concerned with **protecting** and securing the  
operating system and users. Protection measures control the access of processes  
or users to the resources made available by the computer system. Security  
measures are responsible for defending a computer system from external or  
internal attacks.  

Several **data structures** that are fundamental to computer science are widely  
used in operating systems, including lists, stacks, queues, trees, hash functions,  
maps, and bitmaps.  

Computing takes place in a variety of environments. Traditional computing  
involves desktop and laptop PCs, usually connected to a computer network.  
Mobile computing refers to computing on handheld smartphones and tablet  
computers, which offer several unique features. Distributed systems allow  
users to share resources on geographically dispersed hosts connected via  
a computer network. Services may be provided through either the client–  
server model or the peer-to-peer model. Virtualization involves abstracting  
a computer’s hardware into several different execution environments. Cloud  
computing uses a distributed system to abstract services into a “cloud,” where  
users may access the services from remote locations. Real-time operating  
systems are designed for embedded environments, such as consumer devices,  
automobiles, and robotics.  

The free software movement has created thousands of open-source projects,  
including operating systems. Because of these projects, students are able to use  
source code as a learning tool. They can modify programs and test them,  
help find and fix bugs, and otherwise explore mature, full-featured operating  
systems, compilers, tools, user interfaces, and other types of programs.

GNU/Linux and BSD UNIX are open-source operating systems. The advan-  
tages of free software and open sourcing are likely to increase the number and quality of open-source projects, leading to an increase in the number of  
individuals and companies that use these projects.

## **Multiprogram:** 
- Organizing jobs (code and data)

### **Job Pool:**  
- Jobs on disk waiting in disk for main memory.  
- If job in execution has to wait, it goes back to the pool and another one ins.  
  - Effective use of resources.  
  - Time Sharing / Multitasking  
    - Switching  
    - Interactive  
  - Job Scheduling  
  - Swapping  
  - Virtual Memory: Programs larger than physical memory  
     - Logical Memory  
  - File System

#### **Process:** 
Program loaded into memory and executing.

# ***Operating System Operations***  
* Interrupt driven  
* Events >> Interrupt / Trap (Exception)

1. User Mode (1)   
   1. Privileged Instructions >> traps  
2. Kernel mode (0)  
   1. Supervisor mode  
   2. System mode  
   3. Privileged mode  
   4. Privileged Instructions
3. Virtual Machine Manager (VMN)

#### **Timer:** 

Interrupts after periods of time.

# ***Process Management*** 

#### **Program in execution = Process**

#### **Job = Process** 

#### **Time Shared Program = Process** 

A process needs:  
- CPU Time  
- Memory  
- Files  
- I/O devices 
- …  

* Given at start / Allocated at run

#### **Program =/= Process
Program is passive, Process is active** 

Single thread : One Program Counter, to next instruction  
- sequential, one instruction after another  
- Multithread : Multiple Program Counters  
- Counter points to the next instruction to execute in the thread.

#### **Process  = Unit of work**  

#### **System Code => Operating System Processes** 

#### **User Code => User Processes** 

## **The Operating System does the Process Management:** 

1. Scheduling Processes **[P]** and Threads **[H] on the CPU**  
2. Creating/Deleting user’s  **[P]**   
3. Suspending and resuming  **[P]**   
4.  **[P]**  synchronization  
5.  **[P]**  Communication

## **Operating System Services** 

### **User Oriented** 

* User interface (UI)  
  * Command-Line Interface (CLI): Commands as input text  
  * Batch Interface: Commands by files.  
  * Graphical User Interface (GUI)  
* Program Execution.  
  * Load a program into memory.  
  * Run it  
  * End its execution.  
* I/O operations  
  * Files  
  * I/O devices  
* File System Manipulation  
  * Progrmas need to   
    * crate  
    * read  
    * write  
      * files and directories  
      * based on file ownership  
* Communications  
  * between processes  
    * On the same computer  
    * On different computers, Network.  
  * shared memory  
  * Message passing  
* Error management  
  * Detection  
  * Correction

### **Efficiency**  

* Resource Allocation  
  * CPU Cycles  
  * Main Memory  
  * File Storage  
  * ....  
* Accounting  
  * Who uses what  
  * Statistics  
* Protection And Security  
  * Avoid interferences  
  * Protect from outsiders  
  * Authentication (password)  
  * Protection I/O

### **Command Interpreters** 

Some OS has it included as kernel   

In UNIX (and Windows) is **a program**  

The interpreter is called **the SHELL**  
**the Bourne shell, C shell, Bourne-Again shell, Korn shell**  

Commands: Programs with System Calls  

UNIX:
> `rm file.txt`
> - identifies the rm file  
> - loads it into memory  
> - executes it with the parameter file.txt  

New commands can be created with new files

### **Graphical User Interfaces** 

* Desktop  
* Mouse  
* Touchscreen

# ***Memory Management***  
	  
Main Memory: Large array of bytes (billions!) 
- ##### **Byte <- Address**  
- Quickly accessible data  
- Share by CPU and IO devices  
- Instruction Fetch  
    - Central processor <<-- instructions --<< Main Memory  
- Data Fetch  
    - Central processor <<>>--data--<<>>Main Memory (read/write)  
- CPU  
    - Address directly  
    - Access Directly  

### Program Execution
1. Mapped to absolute addresses  
2. Loaded into memory  
3. Execution  
   1. Accesses program instructions and data from memory generating absolute addresses  
4. Program terminates  
   1. Memory space declared available

General-Use computers must keep several programs in memory -> Memory management

##### **Schemes:** 
- Keeping Track of used memory and by who  
- Deciding which processes and data move In/Out memory  
- Allocating/Deallocating

# ***Storage***

### **File**

Abstraction of storage unit.  
Collection of related information, defined by creator.  
usually programs and data  
Organized in directories  
Users access control

### **Operating System File Management** 

- Creating / Deleting Files  
- Supporting primitives for manipulating files/directories  
- Mapping files onto secondary storage  
- Backing up files on stable (nonvolatile) storage media

## **Mass Storage Management**  

- Main memory too small   >>    Secondary Storage  
- Power Loss	>> 	Back Up

#### 	**Disks** 

##### 	**Operating System Disk Management:** 

* Free Space Management  
* Storage allocation  
* Disk Scheduling

#### 	**Tertiary Storage**  

* CDs / DVDs  
* Magnetic tape

* WORM (Write Once, Read Many)   
* RW (Read Write)

### **Caching**  

- Storage System >> Copied ->> Faster Storage [Caché]

```mermaid
flowchart TD
%% Nodes
A["Call From Memory"]:::red
B{"In Caché<br>?"}:::orange
C@{ shape: docs, label: "Memory" }
C:::blue
D@{ shape: paper-tape, label: "To caché" }
D:::purple
E("Return"):::green
E@{ shape: lean-l}

%% Edges
A --> B 
B -->|Yes| E
B -->|No| C
C --> D
D --> E


%% Styling
classDef red fill:#FF8888,stroke:#880000,stroke-width:2px;
classDef green fill:#B2DFDB,stroke:#00897B,stroke-width:2px;
classDef orange fill:#FFE0B2,stroke:#FB8C00,stroke-width:2px;
classDef blue fill:#BBDEFB,stroke:#1976D2,stroke-width:2px;
classDef yellow fill:#FFF9C4,stroke:#FBC02D,stroke-width:2px;
classDef pink fill:#F8BBD0,stroke:#C2185B,stroke-width:2px;
classDef purple fill:#E1BEE7,stroke:#8E24AA,stroke-width:2px;
```


Index register

### **Cache Management**  

##### **Cache Coherency:**  

If a process changes a variable A, A is first changed in HR and then back-propagates. If another process may access A (ex: multicore) it must wait for it to be updated in his accessed memory.  
\+Dirty Bit

### **I/O Systems** {#i/o-systems}

* Memory Management Component  
  * Buffering  
  * Caching  
  * Spooling  
* Device-Driver Interface  
* Drivers

# 

# ***Protection and Security*** 

Computers with:  
- multiple Access / multiple users  
Systems with concurrent execution of multiple processes

#### **Protection= Controlling the Access to data**  

- Authorized / Unauthorized  
- User identifiers (users IDs)  
- Group Identifier (Privilege Escalation)

#### **Security= Avoidance of inappropriate Access**  

- Defense from Attack  
	

# ***Kernel Data Structures***  

- The way data are structured in the system

- Arrays  
  * Main Memory  
  * In fixed bytes  
  * Indexed  
- Lists  
  * Data as Sequence  
  * Variable size  
    * Linked Lists  
      * Single  
      * Double  
      * Circular

- Stacks  
  * Sequentially ordered data  
  * Last In First Out (LIFO)  
  * Push >> Stack  
  * Pop << Stack  
- Queues  
  * Sequentially Ordered data  
  * First In First Out (FIFO)  
  * CPU  
- Trees  
  * May be hierarchically  
  * Parent-->Child  
  * General / binary tree

```mermaid
flowchart LR
 subgraph s1["Singly"]
        B["B"]
        A["A"]
        C["C"]
  end
 subgraph s2["Doubly"]
        B2["B"]
        A2["A"]
        C2["C"]
  end
 subgraph s3["Circularly"]
        B3["B"]
        A3["A"]
        C3["C"]
  end
 subgraph s4["Trees"]
        B4["B"]
        A4["A"]
        C4["C"]
  end
    A --> B
    B --> C
    A2 <--> B2
    B2 <--> C2
    A3 --> B3
    B3 --> C3
    C3 --> A3
    A4 --> B4 & C4
    s1 -.- s2
    s2 -.- s3
    s3 -.- s4

    A@{ shape: notch-pent}
    B@{ shape: notch-pent}
    C@{ shape: notch-pent}
    A2@{ shape: notch-pent}
    B2@{ shape: notch-pent}
    C2@{ shape: notch-pent}
    A3@{ shape: notch-pent}
    B3@{ shape: notch-pent}
    C3@{ shape: notch-pent}
    A4@{ shape: notch-pent}
    B4@{ shape: notch-pent}
    C4@{ shape: notch-pent}
     A:::green
     B:::green
     C:::green
     A2:::green
     B2:::green
     C2:::green
     A3:::green
     B3:::green
     C3:::green
     A4:::green
     B4:::green
     C4:::green
     A:::text
     B:::text
     C:::text
     A2:::text
     B2:::text
     C2:::text
     A3:::text
     B3:::text
     C3:::text
     A4:::text
     B4:::text
     C4:::text

    classDef red fill:#FF8888,stroke:#880000,stroke-width:2px
    classDef green fill:#B2DFDB,stroke:#00897B,stroke-width:2px
    classDef orange fill:#FFE0B2,stroke:#FB8C00,stroke-width:2px
    classDef blue fill:#BBDEFB,stroke:#1976D2,stroke-width:2px
    classDef yellow fill:#FFF9C4,stroke:#FBC02D,stroke-width:2px
    classDef pink fill:#F8BBD0,stroke:#C2185B,stroke-width:2px
    classDef purple fill:#E1BEE7,stroke:#8E24AA,stroke-width:2px
    classDef text color:#424242

```

#### **Hash Functions** 

```mermaid
flowchart RL
    Data@{ shape: diamond, label: "Data"}
    Hash@{ shape: odd, label: "Hashing"}
    Num@{ shape: hex, label: "Number"}

    Data --> Hash --> Num


```
* Simplifies Search in trees  
* Can be an index  
* Two results can come from different inputs: Hash Collision  
  * Linked lists  
    * Lowers efficiency

* Hash Maps  
  * Pairs two datum with Hash functions  
  * Ex: User-()->Password   
* Bitmaps  
  * String of n binary digits: Status of n items (on-off)  
  * better than *8 bits booleans x n*

##### **<linux/list.h>** 

The data structures used in the Linux kernel are available in the kernel source  
code.  
The include file <linux/list.h> provides details of the linked-list  
data structure used throughout the kernel.   
A queue in Linux is known as a kfifo, and its implementation can be found in the kfifo.c file in the  
kernel directory of the source code.   
Linux also provides a balanced binary search tree implementation using red-black trees.  
Details can be found in the include file <linux/rbtree.h>.

	

# ***Computing Environments*** 

## **Traditional Computing**

* PCs -> Network  
* Laptops  
* Portals  
* Network Computers  
* Wireless Networks (movile)  
* Firewalls

## **Movile Computing** {#movile-computing}

* Partability  
* Multimedia  
* GPS/accelerometers/Gyroscopes   
* Apple iOS /Google Android

## **Distributed Systems** 

* Shared Resources  
* Computation speed, functionality, data availability, and reliability.  
* Network: communication path between two or more systems.  
  * TCP/IP is the most common network protocol: the Internet.  
* Distance Based:  
  * LAN Local Area Network  
  * WAN Wide Area Network  
  * MAN Metropolitan Area Network  
  * PAN Personal Area Network  
* Network Operating Systems

## **Client-Server Computing**  

The hardcore stuff is done in servers, and clients work more lightly.  
Computing / File (web servers->web browsers)

## **Peer to peer Computing**  

You switch the role of client-server at need. No server bottleneck.  
Skype: Voice Over IP (VoIP) is a hibrid peer2peer

## **Virtualization**  

Run an OS as an App.  
Emulation  
Interpretation (BASIC, Java)  
Virtual Machines (Multiple OS over an OS)

## **Cloud Computing**  

just… not in the exam dude… wtf. Keep reading.

## **Open Source Operating Systems**  

Source-code format against binex.  
Linux Vs closed source (Apple and Windows)  
You can run Linux on a Windows system using the following simple, free  
approach:  
1\. Download the free “VMware Player” tool from  
[http://www.vmware.com/download/player/](http://www.vmware.com/download/player/)  
and install it on your system.  
2\. Choose a Linux version from among the hundreds of “appliances,” or  
virtual machine images, available from VMware at  
[http://www.vmware.com/appliances/](http://www.vmware.com/appliances/)  
3\. Boot the virtual machine within VMware Player.

# ***File System***  

## **File Structure**  

- Local storage Units  
- Collection of related Information

## **File System**  

- Resides on Secondary Storage (disk)  
- **Interface** to storage, mapping logical to physical  
- Efficient and convenient access to disk  
Allowing data to be stored, located retrieved easily

## **Disk**  

	

### **Contiguous Allocation**  

- Store only Pointer Prime  
- Fragmentación externa: Compactación

### **Linked Allocation**  

- No fragmentation  
Good for lineal reading (movies, music...)

### **File Allocation Table**  

### **Indexed Allocation**   

* Size limitation?  => Mapping (levels)

### **Inodos**  

Está en control block, se llama en el open.  
- Direct pointers to data  
- +Pointer to [Single indirect]  
- +Pointer to [double indirect]  
...

## **Free Space Management** 

- Bit vector / map  
- Free space List

# ***Operating System Design and Implementation***

- Goals and Specifications  
  - Hardware  
  - Type:   
    - Batch, time sharing, single user, multiuser, distributed, real time, general purpose...  
- User Goals:  
  - Convenient, easy, reliable, safe, fast….  
- System Goals:  
  - easy to design, create, maintain,  flexible, reliable, error free, efficient…

## **Mechanisms of Policies**   

Mechanism: How  
Policies: What  
Policies change over time and place.  
A general mechanism insensitive to changes in policy is more desirable.  
Microkernel: Modules, policy free, make user-created kernel with policies.

## ***Llamadas a sistema***

- Interface to the services made available by an operating system.   
- Llama al kernel, interrumpe, y entra a modo protegido  
- Even Simple Programs make heavy use of the Operating System. These are set by the API (Application Programming Interface) that specifies a set of functions. (POSIX API, Java API)

Una función normal hace instrucciones Halt, las llamadas al sistema no.

## **info:**  
```bash
man   
man 2 \~   :  API para la función \~
```
* **`#include <library.h>`**  
* **`return_val   funct_name( par_type parameters )`**

*Process Control*

- end()	: Halt normally  
- abort(): Halt excepcionally.

- load()  
- execute() :other programs

- fork(): 
  - Create process [Windows: CreateProcess() ]  
  - Crea un proceso hijo. Ejecuta el hijo a partir de la llamada   
    - pid_t process ID  
    - PPID Parent Process ID  

- exit() : terminate process  [Windows: ExitProcess() ]  
- wait(): Wait for ?  [Windows: WaitForSingleObject() ]

- get process attributes  
- set process attributes

- wait for time  
- wait event   
- signal event

- allocate memory  
- free memory

*File (and directories) manipulation and management*  
- open() : Open File, or creates  
- create(): Create File  
- delete(): delete file  
- open	:Abre ficheros o direcciones de red, o las crea  
- read()	: read File  
- write() : Escribe de la dirección ram al archivo  
- reposition()  
- close() :Closes File  
- get_file_attributes()  
- set_file_attributes()  
- move()  
- copy()

*Device Manipulation and Management*

- ioctl() : Set Console Mode  
- request():  request device for user’s use  
- release(): releases device from user  
- read(): Read in Console  
- write(): Write in Console  
- reposition()  
- get device attributes  
- set device attributes

*Information Maintenance*  
- time(): get time  
- date(): get date  
- set time  
- set date  
- get system data  
- getpid(): Get Current Process ID  
- set system data  
- get process / file / device  attributes  
- set process / file / device  attributes  
- alarm(): set an alarm  
- sleep():  
- dump(): dump memory

*Communications: Passing messages  OR  Sharing Memory*  
- get_hostid():  
- get_processid()  
- pipe(): Creates PIPE  
- shm_open(): Create File Mapping  
- mmap(): Map view of File. Proyecta un archivo en la RAM. Memoria Compartida  
- open(): create connection  
- close(): delete connection  
- accept connection  
- send message  
- receive message  
- read_message()  
- write_message()  
- close_connection  
- attach remote device  
- detach remote device 

- daemon: system programs provided for connection pourposes  
- Client: Source of comunication  
- Server: Reciving Daemon

*Protection*  
- set_permission()  
- get_permission()  
- allow_user()  
- deny_user()  
- chmod(): Set File Security  
- umask(): Initialize Security Descriptor  
- chown(): Set Security Descriptor Group

*Others*

- lseek	: Posiciona el cursor de lectura o de escritura (modo abierto)  
- dup	: Copia el descriptor de fichero.  
- dup2	: 	“	redirección de ficheros  
- execve : Ejecuta/Reemplaza (en memoria) un archivo binario de un  programa  
- wait	: Espera que el hijo termine  
- pipe	: Tubería unidireccional, interna en proceso (Familia)  
Antes del fork para verlo por todos\!  

- fifo	: Tubería como fichero. Lo pueden usar varios procesos.  
- mkfifo	:Make FIFO  
- sleep	:  
- usleep	:  
- getenv : Get Enviroment variable

## ***System Programs***

Computer Hierarchy:

1. Hardware  
2. Operating System  
3. System Programs / System Utilities  
4. Application Programs  
5. … You  
6. … Your Brain  
7. … Platonic realities?  
8. Dude, Stop

File Management  
Status information  
File Modification  
Programming-language support  
Program loading and execution  
Communications  
Background services (services, subsistems, daemons)

## ***Shell***
- Programa de interacción con la máquina.   
No es parte del Sistema Operativo.  
- Shell scripting: Lenguaje de programación **shell**

## ***Comandos Shell***

- man	: Manual, ayuda.  
- pwd	: Donde estoy / Print Working Directory  
- ls	: Archivos en dirección relativa  
- cd	: Change Directory  
- cd ..	: Back a directory  
- stdin	:   
- kill	: Mata procesos  
- ssh	: Conecta otra máquina  
- ps	: 

- cat	: Escribe de entrada estandar a salida estandar  
- cat > [fichero]	: Redirecciona cat a la salida  [fichero]  
- less [fichero]	: Abre  [fichero].

- printenv: Imprime todas las **variables de entorno**  
  -  `echo $\~` 	:Devuelve el valor de una variable de entorno  
- `echo $HOME`	:La variable HOME  
  - PATH	:Donde busca executables


## ***Script Language***

Set Prompt to “$ “

| PS1="$ " ; export PS1  |
| :---- |

| Hello\_World.sh |
| :---- |
| $ *echo* '\#\!/bin/sh' > my-script.sh| 
| $ *echo* 'echo Hello World\!' >> my-script.sh|
| $ chmod 755 my-script.sh |
| $ ./my-script.sh|
| Hello World\!|
| $ |

| hello-world.sh |
| --------------- | 
| #!/bin/sh| 
| # This is a comment!|
| *echo* Hello World	\# This is a comment, too\! | 
| $ chmod 755 first.sh | 
| $ ./first.sh | 
| Hello World |
| $   |

“Hello” and “World” are parameters!  
**#!** in the first line is not ignored 
 
To make a file executable you must set the eXecutable bit.  
For a Shell Script, the Readable bit must also be set.

| $ *chmod* a+rx my-script.sh|
|---|
| $ ./my-script.sh  |

| echo Hello  World    \# Two Parameters String Inputs 
|---|
| echo Hello      World |
| echo "Hello      World"  # One String Inputs |
| echo "Hello World" |
| echo "Hello * World" |
| echo Hello * World |
| echo Hello      World |
| echo "Hello" World  |
| echo Hello "     " World  |
| echo "Hello "*" World"  |
| echo `hello` world  |
| echo 'hello' world |
| echo Hello * World |
| echo Hello      World  |
| echo "Hello" World  |
| echo Hello "     " World  |
| echo "Hello "\*" World"  |
| echo \`hello\` world  |
| echo 'hello' world  |

Variables:

| var.sh |
| ------ |
| #!/bin/sh 
| MY\_MESSAGE="Hello World" 
| *echo* $MY\_MESSAGE  |

	

| hello-you.sh |
|--------------|
| #!/bin/sh |
| *echo* What is your name? 
| *read* MY\_NAME 
| *echo* "Hello $MY\_NAME."  

Scope

| myvar.sh
|--------|
| #!/bin/sh 
| *echo* "MYVAR is: $MYVAR" 
| MYVAR="Hello User" 
| *echo* "MYVAR is: $MYVAR"  |
| SHELL
| *$* MYVAR="Hello" 
| *$ ./myvar2.sh
| MYVAR is:   \#Doesn’t set the Variable value! 
| MYVAR is: hi there*  |
| SHELL
| *$* MYVAR="Hello" 
| *$ export*  MYVAR 
| *$ ./myvar2.sh
| MYVAR is: Hello  \#sets the Variable value! 
| MYVAR is: hi there 
| $ echo* MYVAR 
| *Hello  \#but is not permanent* |
| SHELL: Source the script!
| *$* MYVAR="Hello" 
| *$ echo* MYVAR 
| *Hello*  
| *$ . ./myvar2.sh      #’.’ sources the script 
| MYVAR is: Hello   
| MYVAR is: hi there  #changes the Variable value! 
| $ echo* MYVAR  
| *hi there  #it stays changed!* |


Derived Variables

| file-you.sh |
| :----------- |
| #!/bin/sh 
| *echo* What is your name? 
| *read* MY\_NAME 
| *echo* "Hello $MY\_NAME." 
| *echo* "I will make a file for you, ${MY\_NAME}\_file" 
| *touch* "${MY\_NAME}\_file" |

| #!/bin/sh 
| :---- |
| MY_MESSAGE="Hello World" 
| *echo* $MY_MESSAGE  |

| #!/bin/sh 
| :---- |
| MY\_MESSAGE="Hello World" 
| *echo* $MY_MESSAGE  |

| #!/bin/sh 
| :---- |
| MY_MESSAGE="Hello World" 
| *echo* $MY_MESSAGE  |

- `[^]	‘...‘ ejecuta lo de dentro y sustituye por el resultado`  
- `[?]	’...’  ejecuta lo de dentro`    
- `[2]	“...” Literal pero interpreta $`  
- `` `ls` ejecuta los archivos de ls ``

## ***Compilation and Codes:***

| **`gcc -o holamundo holamundo.c`** {#gcc--o-holamundo-holamundo.c}
|----|
| `System Calls library:`   
| **`libc`**
| 
| `Data Structures :`  
| 	`Listas`  
| 	`include file  <linux/list.h>`  
| 		**`kfifo`** `is a queue defined in kfifo.c`  
| 	`Arboles`  
| 	`balanced binary search tree: Red-black trees`  
| 	`include file  <linux/rbtree.h>`
