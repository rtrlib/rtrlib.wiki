The RTRlib package includes a very simple command line tool, the rtrclient. It connects to a single RTR-Server via TCP or SSH and prints validated prefix origin data to STDOUT. You can use this tool to get first experiences with the RPKI-RTR protocol. The tool is located at the `tools/` directory.

Having a look into the source code of the `rtrclient` may help to understand and integrate the RTRlib.

## Choose an RTR-Server Implementation
* Download and install one of the following open-source implementations:
 * ​rcynic + rtr-origin
 * ​RIPE NCC Validator
 * BBN Relying Party Software (via rsync://rpki.bbn.com/vm/bbn_rpki30b.tar.gz) 

* OR: Use our public RTR cache-server instance:
 * TCP: rpki-validator.realmv6.org:8282 
 * **Note:** This RTR cache service is only for testing purposes. You should not use it for production deployment.

## Connect to an RTR-Server
* Start the `rtrclient` and connect to `rpki-validator.realmv6.org`: 
```
cd tools/
./rtrclient tcp rpki-validator.realmv6.org 8282
```

* The output shows validated prefix origin data received from the RTR-Server (i.e., data within ROAs that have been validated by the RTR-Server). In detail: 
 * Flag: "+" indicates an announcement record, "-" a withdrawal record
 * Prefix: The prefix within the ROA.
 * Prefix Length: The minimum and maximum prefix lengths.
 * ASN: The AS number of the autonomous system that is authorized to originate this prefix. 

This will look like this: 
```
 Prefix             Prefix Length            ASN
 + 12.0.0.0             8-9         7018
 + 78.192.0.0          10-10       12322
 + 79.192.0.0          10-10        3320
 + 84.128.0.0          10-10        3320
 ...  
```

## Understanding the Code Behind

Create a TCP Transport socket
```C
tr_socket tr_tcp;
tr_tcp_config config = {
      "rpki-validator.realmv6.org",
      8282,
};
```

Configure a RTR socket and associate the transport with it 
```C
rtr_socket rtr;
rtr.tr_socket = &tr_tcp;
```

Create a group of RTR-Servers with preference 1. In this case, it includes only one RTR-Server. 
```C
rtr_mgr_group groups[1];
groups[0].sockets_len = 1;
groups[0].sockets = malloc(1 * sizeof(rtr_socket*));
groups[0].sockets[0] = &rtr;
groups[0].preference = 1;
```

Create a configuration for the RTR Connection Manager and associate groups of RTR-Servers with it. 
```C
rtr_mgr_config conf;
conf.groups = groups;
conf.len = 1;
```

Initialize the RTR Connection Manager with a configuration object, a polling period, a cache timeout, and a callback function. In this case, a polling period of 240 seconds and a cache timeout of 520 seconds will be defined. 
```C
rtr_mgr_init(&conf, 240, 520, &update_cb);
```

Start the RTR Connection Manager 
```C
rtr_mgr_start(&conf);
```

As soon as an update has been received from the RTR-Server, the callbackk function will be invoked. In this example, "update_cb" will be invoked and prints the prefix, the min and max length, as well as the origin AS. 
```C
static void update_cb(struct pfx_table* p, const pfx_record rec, const bool added){
  char ip[INET6_ADDRSTRLEN];
  if(added)
      printf("+ ");
  else
      printf("- ");
  ip_addr_to_str(&(rec.prefix), ip, sizeof(ip));
  printf("%-18s %3u-%-3u %10u\n", ip, rec.min_len, rec.max_len, rec.asn);
}
```

Validate the BGP-Router for 10.10.0.0/24 from the Origin AS 12345. 
```C
ip_addr prefix;
ip_str_to_addr("10.10.0.0", &prefix);
pfxv_state result;
rtr_mgr_validate(&conf, 12345, &prefix, 24, &result);
```

Stop the RTR Connection Manager and release memory.
```C
rtr_mgr_stop(&conf);
rtr_mgr_free(&conf);
free(groups[0].sockets);
```