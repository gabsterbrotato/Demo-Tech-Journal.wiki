## What is an OS?

And OS manages everything inside of a computer
  
an OS has three main roles.  
* Resource Allocator  

* Program Scheduler  

* Program Mediator  
  
  
  It is also responsible for tracking used, and free memory. Also providing memory for a new process  



## Memory Organization  
  
The key goals for memory management are;  
* Relocation. Programs can live anywhere in memory
* Protection, Should not interfere with one another
* sharing, Programs can share with each other if needed.
* Organization, Programs are mapped on available size of memory.

## Memory Management  
  
The OS partitions its memory so other programs can use it.
  
* Fixed partitioning, Memory split into partitions.  
* Variable Partitioning, partition Size based on Program Size.  
  
More with memory management, With Fixed, its simple, and easier to implement and there minimal overload.  
With Variable, its benefits include less wasted space, and programs are less restricted. This both satisfies program protection, and organization.
  
## Memory Management Extras
  
* Relocation: Pages can live anywhere in memory  
* Protection: If it’s not mapped in the page table, a
program can’t get it  
* Sharing: But pages could be mapped to several
programs  
* Organization: Programs think they’re organized, but
physical memory can be optimized for space
