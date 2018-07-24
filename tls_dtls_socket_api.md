# TLS API
The TLS API is designed to create and manage a `tcp_socket` object, provided through the uIP API, in order to establish secure communication towards a remote TCP endpoint.

The context object used by the API is `struct uip_wolfssl_ctx`, which contains information about both the TCP connection and the status of the TLS session associated to the socket.

### tls_socket_register

To create a new context, a contiki application can use the following call:

`struct uip_wolfssl_ctx *tls_socket_register(WOLFSSL_METHOD* method, struct process *p)`

The `method` argument is a pointer to the desired WOLFSSL_METHOD to use for the SSL context. This is created using one of the wolfSSLvXX_XXXX_method() functions to specify SSL/TLS/DTLS protocol level. For more information, refer to the WolfSSL API and examples provided.

The `p` argument is a pointer to the current running process, which can be notified upon session events to optimize power consumption. A contiki process waiting for input from a TLS session can sleep in between receive events by using `PROCESS_WAIT_EVENT`.

### Setting certificates and keys

The wolfSSL API can be used to associate certificate and keys to the newly created `uip_wolfssl_ctx` object. The `WOLFSSL_CTX` can be accessed through the member `ctx` of the structure, and it is initialized automatically when the context is registered.

### tls_socket_accept

Once a server context has been created (e.g. using `wolfSSLv23_server_method()` as the method argument in `tls_socket_register`), the encapsulated TCP socket can be instructed to listen for new connections. The `tcp_socket` uIP object is available using the `conn.tcp` member of the session structure.

To accept a new TLS session on the socket, the application should call:
`int tls_socket_accept(uip_wolfssl_ctx *ctx)`

Using the previously created context. This function will return 0 only when the TLS handshake has been completed, to indicate that it is possible to exchange data using `wolfSSL_write()` and `wolfSSL_read()` on the `ctx` member of the context object.

### tls_socket_connect

In a TLS client, the main application can invoke

`int tls_socket_connect(uip_wolfssl_ctx *sk, const uip_ipaddr_t *addr, uint16_t port)`

using a registered context, created with a client method.

The library takes care of initiating the connection to the server at the address provided via `addr` and `port` arguments, and encapsulates the connector in the context upon success. When `tls_socket_connect` returns 0, the TLS handshake has been successful and the session can now be used to exchange data using `wolfSSL_write()` and `wolfSSL_read()`.


### tls_socket_close()

To terminate the communication, the application calls:

`void tls_socket_close(uip_wolfssl_ctx *sk)`

To ensure that the session objects are released and the connection is terminated.


## DTLS API
The DTLS API is designed to create and manage a `udp_socket` object, provided through the uIP API, in order to establish secure communication towards a remote UDP endpoint.

The context object used by the API is the same as the one used by TLS sockets, `struct uip_wolfssl_ctx`, which contains information about both the UDP communication endpoint and the status of the DTLS session associated to the socket.

### dtls_socket_register

`struct uip_wolfssl_ctx *dtls_socket_register(WOLFSSL_METHOD* method, struct process *p);`

### dtls_set_endpoint

`void dtls_set_endpoint(uip_wolfssl_ctx *sk, const uip_ipaddr_t *addr, uint16_t port);`

### dtls_socket_close

`void dtls_socket_close(uip_wolfssl_ctx *sk);`
