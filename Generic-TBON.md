If developers want to leverage the TBON features (which do not include the monitoring daemons and their functionalities), they can do it by including a set of instructions in their own code. The target information should be sent following these requirements:

* Applications should send the data using sockets to LDAs with the following format: 
  * Key;Value;Key;Value...
* Key represents the name of the field that will store the value. It is a string with a maximum size of 64 bytes.
* Value represents the value of the counter. It is an unsigned long value (8 bytes).

An example of a code that uses this feature can be found in the file "test_daemon.cpp":

> while(1) {
>
>    ps = new Packed_sample();
>
>    /* ... code that collects certain information ... */ 
>
>    ps->pack_sample_generic("field14;18446744073709551615;field2;543;field3;18446744073709551615;field4;1111;field5;123;optionalField;543;");
>
>    ps->packed_ptr++;
>
>    send_monitor_generic(*ps, tmrd);
>
>  }


Note that this functionality only allows the user to send the data through the TBON to the server. So that, at least one instance of LDS should be executed to gather the information. 


### Execution

In order to execute the TBON sender, only the information of destination is required: 

* -s : IP of destination
* -p : port of destination

> ./generic-sender -p \<port\> -s \<IP\>

