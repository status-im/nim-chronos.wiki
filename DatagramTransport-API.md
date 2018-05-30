```nim
proc sendTo*(transp: DatagramTransport, pbytes: pointer, nbytes: int,
             remote: TransportAddress) {.async.} =
  ## Send buffer with pointer ``pbytes`` and size ``nbytes`` using transport
  ## ``transp`` to remote destination address ``remote``.
```

```nim
proc send*(transp: DatagramTransport, pbytes: pointer,
           nbytes: int) {.async.} =
  ## Send buffer with pointer ``pbytes`` and size ``nbytes`` using transport
  ## ``transp`` to remote destination address which was bounded on transport.
```

```nim
proc join*(transp: DatagramTransport) {.async.} =
  ## Wait until the transport ``transp`` will be closed.
```

```nim
  proc close*(transp: DatagramTransport) =
    ## Closes and frees resources of transport ``transp``.
```