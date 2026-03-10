## Bird6.conf details

> `cat /etc/bird/bird6.conf`

```
# BIRD IPv6 Configuration for HYEHOST IPv6 BGP
log syslog all;

router id 199.47.240.153;   # Use your IPv4 address as router-id

protocol kernel {
    persist;                 # Keep kernel routes
    scan time 20;
    import all;
    export all;
}

protocol device {
    scan time 10;
}

protocol static {
    #route 2a0f:6280:1f:2b::/64 via ::;   # Local static route for BGP
}

protocol bgp hyehost6 {
    local as 215464;
    neighbor 2a0f:6280:1f::10 as 47272;

    source address 2a0f:6280:1f:2b::1;

    multihop 2;

    import all;

    export filter {
        if net ~ [ 2a0f:6280:1f:2b::/64 ] then accept;
        reject;
    };
}

```
