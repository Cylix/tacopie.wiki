`tacopie::tcp_socket` is the class providing low-level TCP socket features.

The tcp_socket provides a simple but convenient abstraction to unix and windows sockets.

It also provides a socket type checker to ensure that server-only operations are only processable on server sockets, and client-only operations are only processable on client sockets.






# Enums
## type
```cpp
  enum class type {
    CLIENT,
    SERVER,
    UNKNOWN
  };
```

Possible types of a TCP socket, either a client or a server
Type is used to prevent the used of client specific operations on a server socket (and vice-versa)

UNKNOWN is used when socket type could not be determined for now (for example, when the socket was just created but no operation was performed on it).




# Methods
## custom constructor
```cpp
  tcp_socket(fd_t fd, const std::string& host, std::uint32_t port, type t);
```

**Description**

Create a new `tcp_socket` from existing file descriptor and associated data (host, port and type).

**Parameters**

|Type|Description|
|----|-----------|
|`fd_t`|File descriptor to use to initialize the tcp_socket|
|`const std::string&`|Hostname associated to the file descriptor|
|`std::uint32_t`|Port associated to the file descriptor|
|`type`|Type of the socket (server or client)|



## custom constructor
```cpp
  explicit tcp_socket(tcp_socket&& socket);
```

**Description**

Constructor a new `tcp_socket` from a `tcp_socket` which is moved (and not copied).

**Parameters**

|Type|Description|
|----|-----------|
|`tcp_socket&&`|Reference to the tcp_socket to be moved to initialize the tcp_client|






## operator==
```cpp
  bool operator==(const tcp_socket& rhs) const;
```

**Description**

Comparison operator overload.

**Parameters**

|Type|Description|
|----|-----------|
|`const tcp_socket&`|Reference to the tcp_socket to compare with|

**Return value**

Returns true when the underlying sockets are the same (same file descriptor and socket type).





## operator!=
```cpp
  bool operator!=(const tcp_socket& rhs) const;
```

**Description**

Comparison operator overload.

**Parameters**

|Type|Description|
|----|-----------|
|`const tcp_socket&`|Reference to the tcp_socket to compare with|

**Return value**

Returns true when the underlying sockets are different (different file descriptor or socket type).




## recv
```cpp
  std::vector<char> recv(std::size_t size_to_read);
```

**Description**

Read data synchronously from the underlying socket.

Socket must be of type `client` to process this operation.
If the type of the socket is unknown, the socket type will be set to `client`.

**Parameters**

|Type|Description|
|----|-----------|
|`std::size_t`|Number of bytes to read (might read less than requested)|

**Return value**

Returns the read bytes.



## send
```cpp
  std::size_t send(const std::vector<char>& data, std::size_t size_to_write);
```

**Description**

Send data synchronously to the underlying socket.

Socket must be of type `client` to process this operation.
If the type of the socket is unknown, the socket type will be set to `client`.

**Parameters**

|Type|Description|
|----|-----------|
|`const std::vector<char>&`|Buffer containing bytes to be written|
|std::size_t|Number of bytes to send|

**Return value**

Returns the number of bytes that were effectively sent.




## connect
```cpp
  void connect(const std::string& host, std::uint32_t port);
```

**Description**

Connect the socket to the remote server.

Socket must be of type `client` to process this operation.
If the type of the socket is unknown, the socket type will be set to `client`.

**Parameters**

|Type|Description|
|----|-----------|
|`const std::string&`|Hostname of the target server|
|std::uint32_t|Port of the target server|


**Return value**

Nothing




## bind
```cpp
  void bind(const std::string& host, std::uint32_t port);
```

**Description**

Binds the socket to the given host and port.

Socket must be of type `server` to process this operation.
If the type of the socket is unknown, the socket type will be set to `server`.

**Parameters**

|Type|Description|
|----|-----------|
|`const std::string&`|Hostname to be bind to|
|std::uint32_t|Port to be bind to|

**Return value**

Nothing.



## listen
```cpp
  void listen(std::size_t max_connection_queue);
```

**Description**

Make the socket listen for incoming connections.

Socket must be of type `server` to process this operation.
If the type of the socket is unknown, the socket type will be set to `server`.

**Parameters**

|Type|Description|
|----|-----------|
|std::size_t|Size of the queue for incoming connections to be processed by the server|

**Return value**

Nothing.



## accept
```cpp
  tcp_socket accept(void);
```

**Description**

Accept a new incoming connection.

Socket must be of type `server` to process this operation.
If the type of the socket is unknown, the socket type will be set to `server`.

**Parameters**

None.

**Return value**

Return the `tcp_socket` associated to the newly accepted connection.



## close
```cpp
  void close(void);
```

**Description**

Close the underlying socket.

**Parameters**

None.

**Return value**

Nothing.




## get_host
```cpp
  const std::string& get_host(void) const;
```

**Description**

Returns the hostname associated to the underlying socket.

**Parameters**

None.

**Return value**

Nothing.



## get_port
```cpp
  std::uint32_t get_port(void) const;
```

**Description**

Returns the port associated to the underlying socket.

**Parameters**

None.

**Return value**

Nothing.




## get_type
```cpp
  type get_type(void) const;
```

**Description**

Returns the type associated to the underlying socket.

**Parameters**

None.

**Return value**

Nothing.



## set_type
```cpp
  void set_type(type t);
```

**Description**

Set type, should be used if some operations determining socket type have been done on the behalf of the tcp_socket instance

**Parameters**

|Type|Description|
|----|-----------|
|`type`|New type of the socket|


**Return value**

Nothing.



## get_fd
```cpp
  fd_t get_fd(void) const;
```

**Description**

Returns the underlying low-level socket.

**Parameters**

None.

**Return value**

Nothing.

