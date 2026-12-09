2 structs: msg_msg, msg_msgseg
msg_msgseg is used if the msg is longer than 0xfd0 bytes (msg_msg has 0x30 header bytes)

without the msg_msg config protection, it goes into the kmalloc-cg-xx slabs.

useful for reading leaks off the heap, and the struct can be corrupted to increase the size of the msg_msg. 

Use MSG_COPY if you don't want to free the chunk ur reading to avoid double free, but with MSG_COPY flag you have to read the entire message even if you have MSG_NOERROR.

