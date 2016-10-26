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
struct tr_socket tr_tcp;
char tcp_host[]	= "rpki-validator.realmv6.org";
char tcp_port[]	= "8282";

struct tr_tcp_config tcp_config = {
    tcp_host,   //IP
    tcp_port,   //Port
    NULL        //Source address
};
tr_tcp_init(&tcp_config, &tr_tcp);

struct rtr_socket rtr_tcp;
rtr_tcp.tr_socket = &tr_tcp;
```

Create a group of RTR-Servers with preference 1. In this case, it includes only one RTR-Server. 
```C
rtr_mgr_group groups[1];
groups[0].sockets = malloc(sizeof(struct rtr_socket*));
groups[0].sockets_len = 1;
groups[0].sockets[0] = &rtr_tcp;
groups[0].preference = 1; 
```

Initialize the RTR Connection Manager with a configuration object, the group(s), number of groups, a refresh interval, an expiration interval, and retry interval, as well as callback functions. In this case, a refresh interval of 30 seconds, a 600s expiration timeout, and a 600s retry interval will be defined.
```C
struct rtr_mgr_config *conf;
int ret = rtr_mgr_init(&conf, groups, 1, 30, 600, 600, pfx_update_fp, spki_update_fp, status_fp, NULL);
```

Start the RTR Connection Manager 
```C
rtr_mgr_start(conf);
```

As soon as an update has been received from the RTR-Server, the callback function will be invoked. In this example, "update_cb" will be invoked and prints the prefix, the min and max length, as well as the origin AS. 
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
struct lrtr_ip_addr pref;
lrtr_ip_str_to_addr("10.10.0.0", &pref);
enum pfxv_state result;
const uint8_t mask = 24;
rtr_mgr_validate(conf, 12345, &pref, mask, &result);
```

Stop the RTR Connection Manager and release memory.
```C
rtr_mgr_stop(conf);
rtr_mgr_free(conf);
free(groups[0].sockets);
```