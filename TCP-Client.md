`tacopie::tcp_client` is the class providing TCP Client features.

The tcp_client works `asynchronously`, either for writing and reading operations.

# Structures
## read_result
```cpp
  struct read_result {
    bool success;
    std::vector<char> buffer;
  };
```

This structure is used to store read requests result.

||Type|Field|Description||
|-----|-----|------------|
|bool|success|Whether the read operation has succeeded or not. If false, the client has been disconnected|
|std::vector<char>|buffer|Vector containing the read bytes|

## write_result
```cpp
  struct write_result {
    bool success;
    std::size_t size;
  };
```

This structure is used to store write requests result.

||Type|Field|Description||
|-----|-----|------------|
|bool|success|Whether the write operation has succeeded or not. If false, the client has been disconnected|
|std::size_t|size|Number of bytes written|

## read_request
```cpp
  struct read_request {
    std::size_t size;
    async_read_callback_t async_read_callback;
  };
```

This structure is used to store read requests.

||Type|Field|Description||
|-----|-----|------------|
|std::size_t|size|Number of bytes to read|
|tcp_client::async_read_callback_t|async_read_callback|Callback to be called on operation completion|

## write_request
```cpp
  struct write_request {
    std::vector<char> buffer;
    async_write_callback_t async_write_callback;
  };
```

This structure is used to store write requests.

||Type|Field|Description||
|-----|-----|------------|
|std::vector<char>|buffer|Bytes to be written|
|tcp_client::async_write_callback_t|async_write_callback|Callback to be called on operation completion|

# Typedefs
## async_read_callback_t
```cpp
  typedef std::function<void(tcp_client&, const read_result&)> async_read_callback_t;
```

||Type|Description||
|-----|------------|
|tcp_client&|Reference to the tcp_client that triggered the callback|
|const read_result&|Result of the operation|

### async_write_callback_t
```cpp
  typedef std::function<void(tcp_client&, const write_result&)> async_write_callback_t;
```

||Type|Description||
|-----|------------|
|tcp_client&|Reference to the tcp_client that triggered the callback|
|const write_result&|Result of the operation|
